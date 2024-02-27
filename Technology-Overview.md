The toolbox consists of these technologies:

## Database

The main database is a postgres database.

The database schema is managed as code with [db-migrate](https://db-migrate.readthedocs.io/en/latest/).

## Server

The REST API server is implemented with [Loopback 4](https://loopback.io/) and runs on a node server.

A script auto-creates a SDK for the client.

## Client

The client is a [single page application](https://en.wikipedia.org/wiki/Single-page_application) (SPA).

The SPA is the most complex component of the three layers and makes use of a variety of technologies:

- A [Nx](https://nx.dev/) workspace wraps the client code and provides Nx is a build system with built-in tooling like code generators.
- The main application is implemented with [Angular 2+](https://angular.io/)
- [Angular Material](https://material.angular.io/) is used as UI component library
- The state of the application is (mostly) managed by [NgRx](https://ngrx.io/)
- [RxJs](https://rxjs.dev/) is used to reactively query the state.
- Loopback 4 SDK is used to call the Rest API


