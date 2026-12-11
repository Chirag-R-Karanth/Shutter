# Shutter
<p>This is a passion project to make a Letterboxed type local site to rank and tell my feeling of a show or piece of media</p>

# Architecture Diagram
```mermaid
flowchart

subgraph group_frontend_apps["Frontend applications"]
  node_app_shell["Vanilla archive app<br/>[app.js]"]
  node_static_ui["Static UI helpers<br/>[ui.js]"]
  node_static_pages["Static archive pages"]
  node_login_page["Login page<br/>[login.js]"]
end

subgraph group_metadata_search["Metadata search"]
  node_provider_router["Provider router<br/>[index.js]"]
  node_tmdb_provider["TMDB provider<br/>[tmdb.js]"]
  node_anilist_provider["AniList provider<br/>[anilist.js]"]
  node_openlibrary_provider["Open Library provider<br/>[openlibrary.js]"]
  node_igdb_provider["IGDB provider<br/>[igdb.js]"]
  node_igdb_proxy["IGDB local proxy<br/>[dev_server.py]"]
end

subgraph group_data_and_auth["Data and authentication"]
  node_archive_repo["Archive repository<br/>[archive.js]"]
  node_vanilla_supabase["Vanilla Supabase client<br/>[supabase.js]"]
  node_vanilla_config["Vanilla browser config<br/>[config.js]"]
  node_static_supabase["Static Supabase client<br/>[supabase.js]"]
  node_static_config["Static browser config<br/>[config.js]"]
  node_static_auth["Static authentication<br/>[auth.js]"]
  node_static_api["Static data API<br/>[api.js]"]
  node_media_database[("Supabase media table<br/>[schema.sql]")]
end

node_user(("Archive user"))
node_tmdb_api(("TMDB API"))
node_anilist_api(("AniList API"))
node_openlibrary_api(("Open Library API"))
node_igdb_api(("IGDB API"))

node_user -->|"browses archive"| node_app_shell
node_app_shell -->|"calls archive operations"| node_archive_repo
node_app_shell -->|"searches metadata"| node_provider_router
node_provider_router -->|"dispatches to TMDB"| node_tmdb_provider
node_provider_router -->|"dispatches to AniList"| node_anilist_provider
node_provider_router -->|"dispatches to OpenLibrary"| node_openlibrary_provider
node_provider_router -->|"dispatches to IGDB"| node_igdb_provider
node_tmdb_provider -->|"reads API key"| node_vanilla_config
node_tmdb_provider -->|"fetches metadata"| node_tmdb_api
node_anilist_provider -.->|"fetches metadata"| node_anilist_api
node_openlibrary_provider -.->|"fetches metadata"| node_openlibrary_api
node_igdb_provider -->|"reads proxy URL"| node_vanilla_config
node_igdb_provider -->|"requests via proxy"| node_igdb_proxy
node_igdb_proxy -->|"proxies IGDB search"| node_igdb_api
node_archive_repo -->|"uses Supabase client"| node_vanilla_supabase
node_vanilla_supabase -->|"reads project config"| node_vanilla_config
node_archive_repo -->|"reads writes media"| node_media_database
node_login_page -->|"calls sign-in"| node_static_auth
node_login_page -->|"renders with UI helpers"| node_static_ui
node_static_auth -->|"uses Supabase client"| node_static_supabase
node_static_supabase -->|"reads project config"| node_static_config
node_static_api -->|"uses Supabase client"| node_static_supabase
node_static_pages -->|"uses UI helpers"| node_static_ui
node_static_pages -->|"checks authentication"| node_static_auth
node_static_pages -.->|"includes login page"| node_login_page

click node_app_shell "https://github.com/chirag-r-karanth/shutter/blob/main/js/app.js"
click node_static_ui "https://github.com/chirag-r-karanth/shutter/blob/main/static/js/ui.js"
click node_static_pages "https://github.com/chirag-r-karanth/shutter/tree/main/static/js/pages"
click node_login_page "https://github.com/chirag-r-karanth/shutter/blob/main/static/js/pages/login.js"
click node_provider_router "https://github.com/chirag-r-karanth/shutter/blob/main/js/providers/index.js"
click node_tmdb_provider "https://github.com/chirag-r-karanth/shutter/blob/main/js/providers/tmdb.js"
click node_anilist_provider "https://github.com/chirag-r-karanth/shutter/blob/main/js/providers/anilist.js"
click node_openlibrary_provider "https://github.com/chirag-r-karanth/shutter/blob/main/js/providers/openlibrary.js"
click node_igdb_provider "https://github.com/chirag-r-karanth/shutter/blob/main/js/providers/igdb.js"
click node_igdb_proxy "https://github.com/chirag-r-karanth/shutter/blob/main/dev_server.py"
click node_archive_repo "https://github.com/chirag-r-karanth/shutter/blob/main/js/archive.js"
click node_vanilla_supabase "https://github.com/chirag-r-karanth/shutter/blob/main/js/supabase.js"
click node_vanilla_config "https://github.com/chirag-r-karanth/shutter/blob/main/js/config.js"
click node_static_supabase "https://github.com/chirag-r-karanth/shutter/blob/main/static/js/supabase.js"
click node_static_config "https://github.com/chirag-r-karanth/shutter/blob/main/static/js/config.js"
click node_static_auth "https://github.com/chirag-r-karanth/shutter/blob/main/static/js/auth.js"
click node_static_api "https://github.com/chirag-r-karanth/shutter/blob/main/static/js/api.js"
click node_media_database "https://github.com/chirag-r-karanth/shutter/blob/main/supabase/schema.sql"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_app_shell,node_static_ui,node_static_pages,node_login_page,node_user toneBlue
class node_provider_router,node_tmdb_provider,node_anilist_provider,node_openlibrary_provider,node_igdb_provider,node_igdb_proxy toneAmber
class node_archive_repo,node_vanilla_supabase,node_vanilla_config,node_static_supabase,node_static_config,node_static_auth,node_static_api,node_media_database,node_tmdb_api,node_anilist_api,node_openlibrary_api,node_igdb_api toneMint
```
