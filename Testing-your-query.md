Initially we were using [overblog/graphiql-bundle](https://github.com/overblog/GraphiQLBundle) but since it's hard keep it in sync with major symfony release we are moving to usage of open-source graphql clients.

The most popular is [graphiql](https://github.com/graphql/graphiql) which can be installed as [chrome extension](https://chromewebstore.google.com/detail/graphiql-extension/jhbedfdjpmemmbghfecnaeeiokonjclb), or you can go with [altair](https://altairgraphql.dev/#download) and install it as an app.

After installation enter url of your graphql endpoint (the default one if you're using [Symfony CLI](https://symfony.com/doc/current/setup/symfony_server.html) will be `https://127.0.0.1:8000/graphql`). And that's it, happy developing.
<img width="1244" alt="image" src="https://github.com/user-attachments/assets/054ae293-7e1f-4e89-90e1-d36f2e120bab">
