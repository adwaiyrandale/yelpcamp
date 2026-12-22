# YelpCamp

A campground listing and review app built for [Colt Steele's Web Developer Bootcamp](https://www.udemy.com/course/the-web-developer-bootcamp/). Visitors can browse campgrounds and maps; signed-in users can add campgrounds, upload images, and leave reviews.

## Configure

Use Node.js, npm, and a running MongoDB instance. Set the variables below in the environment or in an untracked `.env` file at the repository root. The app loads `.env` unless `NODE_ENV` is `production`.

| Variable | Purpose |
| --- | --- |
| `MAPBOX_TOKEN` | Required for the geocoder; also rendered into the browser maps. Use a public token. |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_KEY`, `CLOUDINARY_SECRET` | Cloudinary credentials used for campground image uploads and removal. |
| `DB_URL` | MongoDB URL for app data and sessions; defaults to `mongodb://localhost:27017/yelp-camp`. |
| `SECRET` | Session secret. Set your own rather than relying on the development fallback. |
| `PORT` | HTTP port; defaults to `3000`. |

`app.js` hard-codes a Cloudinary account in the content security policy. If you use a different account, the upload can succeed while the browser blocks the image. The `imgSrc` allowlist needs to match your account.

## Run locally

From the repository root:

```sh
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000), or use your configured port. You can register and create a campground without seeding the database. The optional `seeds/index.js` script targets the default local database, deletes all campgrounds there, and uses a hard-coded author ID.

## Routes

| Route | Purpose |
| --- | --- |
| `/` | Home page. |
| `/register`, `/login`, `/logout` | Account and session actions. |
| `/campgrounds`, `/campgrounds/:id` | Browse listings and view a campground. |
| `/campgrounds/new`, `/campgrounds/:id/edit` | New and edit forms. You must sign in to create a listing; only its author can edit or delete it. |
| `POST /campgrounds/:id/reviews` | Leave a review while signed in. |
| `DELETE /campgrounds/:id/reviews/:reviewId` | Delete your own review. |
