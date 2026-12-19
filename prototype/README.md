# Viverasmus

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 17.3.17.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Run with Docker

Build and start the Angular app and Spring Boot photo API with Docker Compose:

```sh
docker compose up --build
```

Open [http://localhost:8080](http://localhost:8080). Angular routes are served through the app shell, so direct links and page refreshes work. PostgreSQL is available on `localhost:5432` with database/user `viverasmus`. Copy `.env.example` to `.env` and change `POSTGRES_PASSWORD` to set a local password. The database survives `docker compose down`; `docker compose down -v` removes its data volume. Stop the containers with `Ctrl+C`, or run `docker compose down` from another terminal.

## Where to keep real listing photos

Put the original photos for apartments and rooms in `prototype/apartment-photos/` (this directory, next to `docker-compose.yml`). The folder is mounted into the backend container, and its files are served through `/api/photos/files/...`. Organize photos under a folder for each property, with separate room folders and a `ZONA COMUNES` folder for shared spaces. For example:

```text
apartment-photos/
└── PROPERTY-NAME/
    ├── HAB1/
    │   ├── HAB1-1.jpg
    │   └── HAB1-2.jpg
    └── ZONA COMUNES/
        └── COMUN-1.jpg
```

Use the property and room folder names expected by the listing data. Existing photos can be served directly from these folders. Photos added through the upload API also use this storage, with uppercase property folders, room names such as `HAB1/`, and shared-space names such as `ZONA COMUNES/`. Uploads can be JPG, PNG, GIF, or WebP files up to 15 MB.

Listing and room data is loaded from PostgreSQL and managed through the Spring Boot API.

If you already have uploads in the previous Docker storage, copy them into the new photo folder before recreating the containers:

```sh
docker compose cp backend:/data/uploads/. ./apartment-photos/
docker compose up -d --build
```

For local development, start the backend first:

```sh
docker compose up -d db
cd backend
mvn spring-boot:run
```

Then, in another terminal, start Angular from `prototype` with `npm start`. Angular's dev-server proxy forwards `/api` requests to the backend at `localhost:8081`.

Flyway creates the property/room schema and seeds Viverasmus's current listings on the first backend startup. The migrations are in `backend/src/main/resources/db/migration/`; they seed 10 properties and 69 rooms, each with `deletable = false`, plus their amenities and photo references. Spring Boot connects through Spring Data JPA and exposes listing and room endpoints used by Angular. The photo and listing endpoints do not yet require authentication, so add Spring Security before exposing this prototype publicly.

To build and run the image without Compose:

```sh
docker build -t viverasmus .
docker run --rm -p 8080:80 viverasmus
```

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.io/cli) page.
