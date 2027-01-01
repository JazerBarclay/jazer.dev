# jazer.dev

The code behind my website, [jazer.dev](https://jazer.dev/), and the blog I built for it in 2021.

| Folder | What it is | Live |
| --- | --- | --- |
| `www/` | Homepage, project case studies and contact form | Yes, at [jazer.dev](https://jazer.dev/) |
| `blog/` | React front-end for the blog | No |
| `api/` | Express and PostgreSQL API for the blog | No |
| `deploy/` | NGINX config, database schema and server scripts from 2021 | No |

## Publishing

Every push to `main` copies `www/` to the server and deletes anything there that isn't in `www/`. Work on a branch and merge when it's ready. The other folders are not copied.

## Running the blog locally

You need Docker and Node 16. The blog does not build on Node 22.

1. Start the database, which also loads the schema and sample posts:

   ```
   cd deploy/database
   bash docker-pg-example.sh
   ```

2. In `api/`, copy `.env.example` to `.env`, fill in the values, then run:

   ```
   npm install
   npm run dev
   ```

3. In `blog/`, run:

   ```
   npm install
   npm start
   ```
