# Projeto Resenha

## Sem servidor Python

O aplicativo fica em `main.html`. Login, banco de dados e arquivos sao hospedados no Supabase; o HTML e apenas o cliente. Publique o arquivo em um host estatico ou abra-o com uma extensao como Live Server. Abrir por `file://` pode ser bloqueado pelo navegador por CORS.

Os CDs individuais dos jogos aparecem no mural junto com os CDs de musica; cada um abre sua propria tela ampla. Jogo da velha e Snake funcionam offline. Desenha & Adivinha, Misterio na Praca e Praca da Resenha usam Supabase Realtime e exigem login. A praca, os mapas e o editor de avatar usam cenas 3D renderizadas por Three.js; e necessario carregar a biblioteca pela internet. Avatares compartilhados, placar global e historico de mensagens tambem precisam do SQL de jogos abaixo.

Os arquivos MP3 de ate 670 MiB (702545920 bytes, cerca de 703 MB decimais) usam upload resumivel em partes (TUS) para o bucket `resenha-media`; isso permite acompanhar o progresso e recuperar falhas de rede durante o envio. `public.tracks.audio_url` guarda o endereco da faixa. O player so lista arquivos existentes nesse bucket, nao links externos. Publique apenas audio que voce tenha direito de compartilhar; o app nao tenta ocultar a origem ou contornar licencas.

**Importante:** o limite de 670 MiB exige um projeto Supabase no plano Pro ou superior. O plano Free tem um limite global maximo de 50 MB, que nao pode ser aumentado por SQL nem pela configuracao do bucket. No dashboard, abra Storage > Settings e aumente Global file size limit para pelo menos 670 MiB (702545920 bytes). O bloco SQL abaixo configura o limite do bucket, mas nao substitui esse limite global.

## Configurar o Supabase

1. Crie um projeto em [supabase.com/dashboard](https://supabase.com/dashboard).
2. No SQL Editor do projeto, execute todo o SQL abaixo. Para aplicar atualizacoes de politicas, execute novamente o bloco completo; ele nao apaga contas nem musicas. As tabelas `game_profiles`, `snake_scores` e `plaza_messages` habilitam avatares, placar global e historico da praca.
3. Em Authentication > Providers > Email, desative a opcao "Confirm email" para permitir cadastro sem enviar e-mail de confirmacao e entrar logo apos criar a conta. Defina o minimo de senha como 12 caracteres. Contas criadas antes de desativar essa opcao continuam sem confirmacao; confirme-as manualmente em Authentication > Users. Se o cadastro nao devolver uma sessao, a pagina avisa que a confirmacao ainda esta ativa.
4. A Project URL e a chave publica `anon`/`publishable` ja estao configuradas no inicio do script de `main.html`. A Project URL e diferente do dominio do site. Se trocar ou rotacionar a chave, atualize as constantes `SUPABASE_URL` e `SUPABASE_KEY`. Nunca coloque uma chave `service_role` ou `secret` no HTML.
5. Publique `main.html` em `https://projeto-resenha.htmly.com.br` com HTTPS ativo. Em Authentication > URL Configuration, configure o Site URL como `https://projeto-resenha.htmly.com.br` e adicione `https://projeto-resenha.htmly.com.br/**` em Redirect URLs.

```sql
create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  name text not null check (char_length(name) between 1 and 80),
  nickname text not null check (char_length(nickname) between 1 and 40),
  avatar_url text,
  created_at timestamptz not null default now()
);

create table if not exists public.tracks (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references public.profiles(id) on delete cascade,
  title text not null check (char_length(title) between 1 and 120),
  audio_url text,
  cover_url text,
  created_at timestamptz not null default now()
);

create table if not exists public.playlists (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references public.profiles(id) on delete cascade,
  name text not null check (char_length(name) between 1 and 80),
  created_at timestamptz not null default now()
);

create table if not exists public.playlist_tracks (
  playlist_id uuid not null references public.playlists(id) on delete cascade,
  track_id uuid not null references public.tracks(id) on delete cascade,
  position integer not null default 0,
  primary key (playlist_id, track_id)
);

create table if not exists public.game_profiles (
  user_id uuid primary key references public.profiles(id) on delete cascade,
  avatar jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

create table if not exists public.snake_scores (
  user_id uuid primary key references public.profiles(id) on delete cascade,
  score integer not null check (score between 0 and 1000000),
  updated_at timestamptz not null default now()
);

create table if not exists public.plaza_messages (
  id bigint generated always as identity primary key,
  user_id uuid not null references public.profiles(id) on delete cascade,
  message text not null check (char_length(btrim(message)) between 1 and 300),
  created_at timestamptz not null default now()
);

create index if not exists tracks_user_id_idx on public.tracks(user_id);
create index if not exists playlists_user_id_idx on public.playlists(user_id);
create index if not exists snake_scores_score_idx on public.snake_scores(score desc);
create index if not exists plaza_messages_created_at_idx on public.plaza_messages(created_at desc);

grant usage on schema public to anon, authenticated;

alter table public.profiles enable row level security;
alter table public.tracks enable row level security;
alter table public.playlists enable row level security;
alter table public.playlist_tracks enable row level security;
alter table public.game_profiles enable row level security;
alter table public.snake_scores enable row level security;
alter table public.plaza_messages enable row level security;

grant select on public.profiles to anon, authenticated;
grant update (name, nickname, avatar_url) on public.profiles to authenticated;
grant select on public.tracks to anon, authenticated;
grant insert (id, user_id, title, audio_url, cover_url) on public.tracks to authenticated;
grant select on public.playlists to anon, authenticated;
grant insert, delete on public.playlists to authenticated;
grant select on public.playlist_tracks to anon, authenticated;
grant insert, delete on public.playlist_tracks to authenticated;
grant select, insert, update on public.game_profiles to authenticated;
grant select, insert, update on public.snake_scores to authenticated;
grant select, insert on public.plaza_messages to authenticated;
grant usage, select on sequence public.plaza_messages_id_seq to authenticated;
grant select, insert on realtime.messages to authenticated;

drop policy if exists "receive own resenha game whispers" on realtime.messages;
create policy "receive own resenha game whispers" on realtime.messages for select to authenticated
  using (realtime.topic() = 'resenha:whisper:' || (select auth.uid())::text);
drop policy if exists "send resenha game whispers" on realtime.messages;
create policy "send resenha game whispers" on realtime.messages for insert to authenticated
  with check (realtime.topic() like 'resenha:whisper:%');

drop policy if exists "profiles are public" on public.profiles;
create policy "profiles are public" on public.profiles for select to anon, authenticated using (true);
drop policy if exists "users update own profile" on public.profiles;
create policy "users update own profile" on public.profiles for update to authenticated
  using (id = (select auth.uid())) with check (id = (select auth.uid()));

drop policy if exists "tracks are public" on public.tracks;
create policy "tracks are public" on public.tracks for select to anon, authenticated using (true);
drop policy if exists "Permitir inserir em tracks" on public.tracks;
drop policy if exists "users publish own tracks" on public.tracks;
create policy "users publish own tracks" on public.tracks for insert to authenticated
  with check (user_id = (select auth.uid()));

drop policy if exists "playlists are public" on public.playlists;
create policy "playlists are public" on public.playlists for select to anon, authenticated using (true);
drop policy if exists "users manage own playlists" on public.playlists;
create policy "users manage own playlists" on public.playlists for all to authenticated
  using (user_id = (select auth.uid())) with check (user_id = (select auth.uid()));

drop policy if exists "playlist tracks are public" on public.playlist_tracks;
create policy "playlist tracks are public" on public.playlist_tracks for select to anon, authenticated using (true);
drop policy if exists "users manage own playlist tracks" on public.playlist_tracks;
create policy "users manage own playlist tracks" on public.playlist_tracks for all to authenticated
  using (exists (
    select 1 from public.playlists p
    where p.id = playlist_id and p.user_id = (select auth.uid())
  ))
  with check (exists (
    select 1 from public.playlists p
    where p.id = playlist_id and p.user_id = (select auth.uid())
  ));

drop policy if exists "game avatars are visible to signed-in users" on public.game_profiles;
create policy "game avatars are visible to signed-in users" on public.game_profiles for select to authenticated using (true);
drop policy if exists "users manage own game avatar" on public.game_profiles;
create policy "users manage own game avatar" on public.game_profiles for all to authenticated
  using (user_id = (select auth.uid())) with check (user_id = (select auth.uid()));

drop policy if exists "snake scores are visible to signed-in users" on public.snake_scores;
create policy "snake scores are visible to signed-in users" on public.snake_scores for select to authenticated using (true);
drop policy if exists "users submit own snake scores" on public.snake_scores;
create policy "users submit own snake scores" on public.snake_scores for insert to authenticated
  with check (user_id = (select auth.uid()));
drop policy if exists "users update own snake score" on public.snake_scores;
create policy "users update own snake score" on public.snake_scores for update to authenticated
  using (user_id = (select auth.uid())) with check (user_id = (select auth.uid()));

drop policy if exists "plaza messages are visible to signed-in users" on public.plaza_messages;
create policy "plaza messages are visible to signed-in users" on public.plaza_messages for select to authenticated using (true);
drop policy if exists "users send own plaza messages" on public.plaza_messages;
create policy "users send own plaza messages" on public.plaza_messages for insert to authenticated
  with check (user_id = (select auth.uid()));

create or replace function public.handle_new_resenha_user()
returns trigger
language plpgsql
security definer
set search_path = ''
as $$
begin
  if new.email is null or lower(new.email) !~ '^[a-z0-9._%+-]+@aluno\.ifsc\.edu\.br$' then
    raise exception 'Use um e-mail @aluno.ifsc.edu.br';
  end if;

  insert into public.profiles (id, name, nickname)
  values (
    new.id,
    left(coalesce(nullif(btrim(new.raw_user_meta_data ->> 'name'), ''), 'Estudante'), 80),
    left(coalesce(nullif(btrim(new.raw_user_meta_data ->> 'nickname'), ''), 'estudante'), 40)
  );
  return new;
end;
$$;

create or replace function public.enforce_resenha_email_domain()
returns trigger
language plpgsql
security definer
set search_path = ''
as $$
begin
  if new.email is null or lower(new.email) !~ '^[a-z0-9._%+-]+@aluno\.ifsc\.edu\.br$' then
    raise exception 'Use um e-mail @aluno.ifsc.edu.br';
  end if;
  return new;
end;
$$;

drop trigger if exists enforce_resenha_email_domain on auth.users;
create trigger enforce_resenha_email_domain
  before insert or update of email on auth.users
  for each row execute function public.enforce_resenha_email_domain();

drop trigger if exists on_resenha_auth_user_created on auth.users;
create trigger on_resenha_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_resenha_user();

insert into public.profiles (id, name, nickname)
select
  u.id,
  left(coalesce(nullif(btrim(u.raw_user_meta_data ->> 'name'), ''), 'Estudante'), 80),
  left(coalesce(nullif(btrim(u.raw_user_meta_data ->> 'nickname'), ''), 'estudante'), 40)
from auth.users u
where lower(u.email) ~ '^[a-z0-9._%+-]+@aluno\.ifsc\.edu\.br$'
on conflict (id) do nothing;

create or replace function public.save_user_playlists(p_playlists jsonb)
returns void
language plpgsql
security invoker
set search_path = ''
as $$
declare
  item jsonb;
  track_item jsonb;
  new_playlist_id uuid;
  track_position integer;
begin
  if auth.uid() is null then
    raise exception 'Entre na sua conta para continuar';
  end if;
  if jsonb_typeof(p_playlists) is distinct from 'array' then
    raise exception 'Lista de playlists invalida';
  end if;
  if jsonb_array_length(p_playlists) > 100 then
    raise exception 'Lista de playlists invalida';
  end if;

  delete from public.playlists where user_id = auth.uid();
  for item in select value from jsonb_array_elements(p_playlists)
  loop
    if jsonb_typeof(item -> 'items') is distinct from 'array'
       or char_length(btrim(item ->> 'name')) not between 1 and 80 then
      raise exception 'Playlist invalida';
    end if;
    insert into public.playlists (user_id, name)
      values (auth.uid(), btrim(item ->> 'name'))
      returning id into new_playlist_id;

    track_position := 0;
    for track_item in select value from jsonb_array_elements(item -> 'items')
    loop
      if jsonb_typeof(track_item) = 'string' then
        insert into public.playlist_tracks (playlist_id, track_id, position)
        select new_playlist_id, (track_item #>> '{}')::uuid, track_position
        where exists (
          select 1 from public.tracks t where t.id = (track_item #>> '{}')::uuid
        )
        on conflict (playlist_id, track_id) do nothing;
        track_position := track_position + 1;
      end if;
    end loop;
  end loop;
end;
$$;

grant execute on function public.save_user_playlists(jsonb) to authenticated;

insert into storage.buckets (id, name, public, file_size_limit, allowed_mime_types)
values (
  'resenha-media',
  'resenha-media',
  true,
  702545920,
  array['image/png', 'image/jpeg', 'image/webp', 'audio/mpeg', 'audio/mp3']
)
on conflict (id) do update set
  public = excluded.public,
  file_size_limit = excluded.file_size_limit,
  allowed_mime_types = excluded.allowed_mime_types;

drop policy if exists "users upload own resenha media" on storage.objects;
drop policy if exists "users update own resenha media" on storage.objects;
drop policy if exists "users delete own resenha media" on storage.objects;
drop policy if exists "authenticated users upload resenha media" on storage.objects;
create policy "authenticated users upload resenha media" on storage.objects for insert to authenticated
  with check (bucket_id = 'resenha-media');

notify pgrst, 'reload schema';
```

O trigger valida o dominio tambem no servidor. O upload resumivel do MP3 aceita arquivos de ate 670 MiB (702545920 bytes) e exige uma sessao autenticada. O projeto deve estar no plano Pro ou superior e o limite global em Storage > Settings deve permitir esse tamanho; o plano Free tem limite maximo de 50 MB. A politica de insercao no Storage foi simplificada para evitar bloqueios por caminho. Os registros de musicas continuam limitados ao dono pela politica RLS de `public.tracks`. Se ja existir a politica `Permitir inserir em tracks`, este bloco a remove antes de criar a politica segura. Nunca configure INSERT para `public` com `WITH CHECK (true)`, pois isso permite publicacao anonima. As capas e os audios ficam publicamente acessiveis para que o mural possa ser ouvido sem expor chaves privadas. O HTML usa apenas a chave publica; nunca publique uma chave `service_role`.

Os jogos em tempo real usam Presence e Broadcast do Supabase Realtime e exigem login. A personalizacao do avatar e salva no perfil do jogo; o placar Snake e as mensagens da praca ficam no banco. As pontuacoes do Snake sao enviadas pelo navegador e nao devem ser tratadas como competitivas/anti-cheat.
