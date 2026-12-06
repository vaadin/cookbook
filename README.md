# Vaadin Cookbook (archived)

The Vaadin Cookbook is retired and this repository is archived. The recipes here are no longer maintained or deployed, and many of them use APIs from older Vaadin versions.

Most recipes were replaced by a built-in component or API, a section in the Vaadin documentation, or an example in the Vaadin use-cases app. [Retire the Cookbook: migration status of all recipes (#446)](https://github.com/vaadin/cookbook/issues/446) lists every recipe and where it ended up, as well as the requests that were still open.

## Where to look instead

- [Vaadin documentation](https://vaadin.com/docs/latest): how to use components and APIs, with examples for Flow and React.
- [Building Apps](https://vaadin.com/docs/latest/building-apps): guides for common application tasks, such as forms, Grid data, uploads and downloads, background jobs and server push.
- [Vaadin use cases](https://github.com/vaadin/use-cases): runnable example apps showing real use cases for a feature area, such as clipboard, grid export, printing, signals and file uploads, together with the gaps found in the current API.
- [Vaadin Directory](https://vaadin.com/directory): add-ons from Vaadin and the community.
- [Vaadin Forum](https://vaadin.com/forum): questions about how to do something with Vaadin.

To request a feature or report a problem, open an issue in the repository of the component or framework, such as [vaadin/flow](https://github.com/vaadin/flow), [vaadin/flow-components](https://github.com/vaadin/flow-components), [vaadin/web-components](https://github.com/vaadin/web-components) or [vaadin/docs](https://github.com/vaadin/docs).

## Running the project

The code is kept for reference. You can still run it locally using

```
mvn
```

or by launching the `Application` class from an IDE. The recipes are then at http://localhost:8080.

If you want to run the project on a different port than 8080, you can do

```
PORT=9090 mvn
```
