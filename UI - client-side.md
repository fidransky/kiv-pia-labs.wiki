**TOTD:**

- touch on differences between server-side and client-side rendered user interfaces (UIs)
- learn about component-based UIs
- implement basic client-side rendered UI for our bikesharing app

## Terms and theory

All user interfaces on the web are running on the same programming languages triplet:

1. HTML
2. CSS
3. JavaScript

However, not all UIs are composed together (rendered) the same way.

### Server-side vs. client-side rendering

Historically, websites used to be mostly rendered on the server-side. With the recent increase of JavaScript capabilities and browser incompatibilities fading away, client-side rendering became a feasible option. How exactly are these two approaches different?

#### Server-side rendering

Using server-side rendering approach means that all HTML is composed together on the server and only then sent over the wire to the browser. All the browser has to do is to actually render the provided HTML, without any heavy-lifting. As you may have guessed, it results in several benefits:

- performance - browser doesn't have to bother with HTML composition using loads of JavaScript so it works great even on low-end mobile devices
- speed - rendering HTML right away is always faster running JavaScript to compose the HTML and then rendering it
- SEO - search engines and other web crawlers don't need to run any JavaScript to fetch page contents

Admittedly, there are some downsides as well:

- interactivity - page navigation as well as forms submission means running the whole roundtrip to server and back
- data transmission - even though individual UI screens share some common parts (header, navigation, ...), these parts are transmitted again and again with each navigation

#### Client-side rendering

Even with client-side rendering, a small HTML skeleton is still provided by the server. However, most of the rendering is actually done by JavaScript. As a result, the browser has to download, parse and execute the JavaScript just to compose the HTML. Only then, the browser can finally render the UI. Ups and downs of this approach are opposite to the server-side rendering.

Since there's only one HTML page downloaded from the server, client-side rendered apps are also called SPAs (single-page applications).

Clearly, when JavaScript is not available, **nothing else** but the small HTML skeleton is rendered. The _JavaScript not available_ situation happens more frequently than you might think. Except for the obvious case when users have JS disabled, there are other occurrences:

- JavaScript failed to download
- JavaScript hasn't finished downloading yet, resulting in _a flash of blank screen_
- some rogue browser extension broke application JavaScript
- &hellip;

Client-side rendering can be implemented using two appoaches:

1. manual DOM manipulation
2. state-based UI (Angular, Vue.js, React, &hellip;)

#### What to use

- For websites and apps consisting of only a few screens, go with server-side rendering.
- For complex and massively interactive web apps, go with client-side rendering.

In practice, a combination of both approaches is often used.

### AJAX and Fetch API

Since SPAs run in a browser, they don't have a direct access to a database (or any other server store). As a result, they often use WS APIs to load the necessary data.

Historically, data loading has been done using AJAX (_Asynchronous JavaScript and XML_). While AJAX is still a viable option, we now have an alternative in [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch).

### Router

Application router is a component which accepts a URL and decides which page should be rendered. Router is typically called upon page navigation, triggered either by clicking a link or submitting a form.

In server-side rendered apps, browser does all the heavy lifting for us. In client-side apps, we have to recreate the behavior.

## Practice

In today's lab, we're going to create yet another simple UI for our bikesharing app using client-side rendering. To do that, we're going to use [Create React App](https://github.com/facebook/create-react-app#creating-an-app) to build a plain React app in Typescript.

### 1. Create React app

Use [Create React App](https://github.com/facebook/create-react-app#creating-an-app) Node.js tool to generate a React app skeleton. Execute the following command in the root folder of your _pia-labs_ project:

```sh
npx create-react-app pia-labs-react-ui --template typescript
```

Then, as instructed, go to the generated folder and start the React app:

```sh
cd pia-labs-react-ui
npm start
```

Open http://localhost:3000 in your browser to see what Create React App generated for you.

Finally, try to create a production build of your app and see what gets created in the `build/` folder:

```sh
npm run build
```

### 2. Generate Typescript client

We're going to use the previously implemented WS API to load data into our React app. Again, we're going to use API specs to generate some code - in this case, in Typescript.

#### 2.1 Generate REST API client

Add yet another submodule to your _pia-labs_ Maven project called _bikesharing-rest-typescript-client_.

Add OpenAPI generator plugin to the `build > plugins` section, copying the configuration from [Github](https://github.com/fidransky/kiv-pia-labs/blob/840a253e6978e71a1cdab6cc2e3f09250fcf6cdd/pia-labs-typescript-client/pom.xml#L28-L40):

```xml
<plugin>
	<groupId>org.openapitools</groupId>
	<artifactId>openapi-generator-maven-plugin</artifactId>
	<version>6.2.0</version>
	<configuration>
		<!-- copy the configuration from GitHub -->
	</configuration>
	<executions>
		<execution>
			<phase>generate-sources</phase>
			<goals>
				<goal>generate</goal>
			</goals>
		</execution>
	</executions>
</plugin>
```

Run `mvn compile` in _bikesharing-rest-typescript-client_ submodule to execute the plugin.

Then, open `target/generated-sources/openapi/src/` folder to see what it generated.

#### 2.2 Build the generated client

The plugin generates source code as a Node.js package written in Typescript. We're going to add the package as a dependency of our _bikesharing-react-ui_ React app. However, before doing so, we must compile the generated code from Typescript to JavaScript.

We're going to use another Maven plugin to execute two _npm_ commands:

1. `npm install` - installs dependencies of the generated package
2. `npm run build` - compiles the package using Typescript compiler

Add `org.codehaus.mojo:exec-maven-plugin` to the `build > plugins` section, copying the executions from [Github](https://github.com/fidransky/kiv-pia-labs/blob/840a253e6978e71a1cdab6cc2e3f09250fcf6cdd/pia-labs-typescript-client/pom.xml#L60-L84):

```xml
<plugin>
	<groupId>org.codehaus.mojo</groupId>
	<artifactId>exec-maven-plugin</artifactId>
	<version>3.0.0</version>
	<configuration>
		<executable>npm</executable>
		<workingDirectory>${project.build.directory}/generated-sources/openapi/</workingDirectory>
	</configuration>
	<executions>
		<!-- copy the executions from GitHub -->
	</executions>
</plugin>
```

#### 2.3 Add the generated client as a dependency

Finally, add the generated and compiled REST API client as a dependency of your React app:

```sh
npm install ..\bikesharing-rest-typescript-client\target\generated-sources\openapi\
```

Now, you can create an instance of the generated `StandsApi` class and use it to load some data from the REST API:

```javascript
import { Configuration, RoomsApi } from 'bikesharing-rest-typescript-client';

// ...

const basePath = 'http://localhost:8080';
const configuration = new Configuration({ basePath });
const standsApi = new StandsApi(configuration);

standsApi.retrieveStands()
	.then((stands) => console.log(stands));
```

### 3. Configure CORS

CORS (_Cross Origin Resource Sharing_) is a browser feature preventing client-side apps running on a different domain (therefore cross-origin) from accessing server resources. By default, browsers block our client-side app running at `localhost:3000` from accessing data using WS API running at `localhost:8080`.

Configure the Spring app to allow CORS for WS API from `localhost:3000` origin by extending the `BeanConfiguration` configuration class:

```java
@Bean
public WebMvcConfigurer corsConfigurer() {
	return new WebMvcConfigurer() {
		@Override
		public void addCorsMappings(@NonNull CorsRegistry registry) {
			registry.addMapping("/**").allowedOrigins("http://localhost:3000");
		}
	};
}
```

### 4. Add router

There are many libraries implementing application router as a React component. One of them, usable in both web and native apps, is [React Router](https://reactrouter.com/en/main/start/tutorial).

Install React Router dependency:

```sh
npm install react-router-dom
```

Create a new React function component called `Router` in `Router.tsx` file:

```ts
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
import App from './App';

const router = createBrowserRouter([
	{
		path: '/',
		element: <App/>,
	},
]);

export default function Router() {
	return (
		<RouterProvider router={router}/>
	)
}
```

Use the newly created `Router` function component in `index.js` instead of the `App`:

```ts
// ...

root.render(
	<React.StrictMode>
		<Router/>
	</React.StrictMode>
);
```

Now, when accessing http://localhost:3000, React Router checks the URL first and matches it to correct route - in our case, the URL path is `/` (root) and so `App` element is rendered.

### 5. Implement base layout and use it for _index_ page listing available bike stands

**base layout:**

Copy the base layout implemented with Bootstrap from the server-side app created in the last lab to `index.html` and `App.tsx` files so that:

- non-interactive markup (such as basic layout and footer) goes to `index.html`
- interactive components (such as header) goes to `App.tsx`

Optionally, split the common header from `App.tsx` to a standalone `Header` function component and use it in `App`.

**chat rooms listing:**

Next, create a new `Index` function component in `Index.tsx` file:

```ts
type Props = {
}

export default function Index(props: Props) {
	// TODO: render a list of chat rooms
	return 'implement me';
}
```

With the `Index` component created, add another route to the `Router` component as a child of the previously created _root_ route:

```ts
{
	path: '/',
	element: <App/>,
	children: [
		{
			index: true,
			element: <Index/>,
		},
	],
},
```

Back to `Index` component: use `useEffect` React hook to load a list of chat rooms on component mount, optionally filtered by `q` query parameter:

```ts
const [ searchParams ] = useSearchParams();

useEffect(() => {
	const query: string | undefined = searchParams.get('q') ?? undefined;

	roomsApi.listRooms({ name: query })
		.then((rooms) => console.log(rooms));

}, [ searchParams ])
```

Store the loaded chat rooms list to the component state defined using `useState` React hook:

```ts
const [ rooms, setRooms ] = useState<RoomVO[]>([]);

// ...

roomsApi.listRooms({ name: query })
	.then((rooms) => setRooms(rooms));
```

Finally, render the chat rooms list stored in the component state as a basic listing:

```ts
return <>
	{rooms.map((room) => {
		return (
			<div key={room.id} className="d-flex flex-row align-items-center py-3 border-bottom">
				<strong>{room.name}</strong>
				<span className="ms-2 badge bg-secondary">N/A</span>
				<Link to={'/room/' + room.id} className="ms-auto btn btn-outline-primary">Join</Link>
			</div>
		);
	})}
</>;
```

### 6. Split WS API calls into a service

In server-side apps, it's not advised to call repositories directly from controllers in the sake of layer separation. Instead, we created a service layer and domain objects sitting and used it to transfer data from controllers to repositories and back.

Same principle applies to client-side apps too. We shouldn't call methods of the generated `StandsApi` class directly from components but rather:

1. define domain objects as Typescript types in `types.ts` file (see [commit d805c9c](https://github.com/fidransky/kiv-pia-labs/commit/d805c9c71a1daf7002b1d42feb48e1f479e72d51))
2. create a service layer calling `StandsApi` methods and mapping value objects (_VOs_) to domain objects in `StandService.ts` file

Then, we use the newly created `StandService` in our `Index` function component.

### 7. Generate GraphQL client (optional)

Instead of REST API, we may as well use the previously implemented GraphQL API in the React app. To generate Typescript types from the GraphQL schema, use [GraphQL Code Generator](https://www.the-guild.dev/graphql/codegen/docs/getting-started).

Install GraphQL codegen as the React app's development dependency:

```sh
npm install -D @graphql-codegen/cli @graphql-codegen/typescript
```

Create GraphQL codegen's configuration in `codegen.ts` file:

```ts
import type { CodegenConfig } from '@graphql-codegen/cli'

const config: CodegenConfig = {
	schema: '../bikesharing-graphql-api/src/main/resources/graphql/schema.graphqls',
	generates: {
		'./src/generated-types.ts': {
			plugins: ['typescript'],
		},
	},
}
export default config
```

Use GraphQL codegen to generate Typescript types to `generated-types.ts` file:

```sh
graphql-codegen
```

Implement `GraphQLClient` and `GraphQLMappers`.

Use `GraphQLClient` in `StandService` to load bike stands using GraphQL API instead of REST API.

## Sources

- https://gomakethings.com/spas-were-a-mistake/
- https://reactjs.org/docs/getting-started.html
- https://leafletjs.com/examples/quick-start/
- https://react-leaflet.js.org/docs/start-installation/
