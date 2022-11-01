**TOTD:**

- learn about component-based UIs
- implement basic client-side rendered UI for our chat rooms app

## Terms and theory

> Even with client-side rendering, a small HTML skeleton is still provided by the server. However, most of the rendering is actually done by JavaScript. As a result, the browser has to download, parse and execute the JavaScript just to compose the HTML. Only then, the browser can finally render the UI.

Since there's only one HTML page downloaded from the server, client-side rendered apps are also called SPAs (single-page applications).

Clearly, when JavaScript is not available, **nothing else** but the small HTML skeleton is rendered. The _JavaScript not available_ situation happens more frequently than you might think. Except for the obvious case when users have JS disabled, there are other occurrences:

- JavaScript failed to download
- JavaScript hasn't finished downloading yet, resulting in _a flash of blank screen_
- some rogue browser extension broke application JavaScript
- ...

### AJAX and Fetch API

Since SPAs run in a browser, they don't have a direct access to a database (or any other server store). As a result, they often use WS APIs to load the necessary data.

Historically, data loading has been done using AJAX (_Asynchronous JavaScript and XML_). While AJAX is still a viable option, we now have an alternative in [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch).

### Router

Application router is a component which accepts a URL and decides which page should be rendered. Router is typically called upon page navigation, triggered either by clicking a link or submitting a form.

In server-side rendered apps, browser does all the heavy lifting for us. In client-side apps, we have to recreate the behavior.

## Practice

In today's lab, we're going to create yet another simple UI for our chat rooms app using client-side rendering. To do that, we're going to use [Create React App](https://github.com/facebook/create-react-app#creating-an-app) to build a plain React app in Typescript.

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

Add yet another submodule to your _pia-labs_ Maven project called _pia-labs-typescript-client_.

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

Run `mvn compile` in _pia-labs-typescript-client_ submodule to execute the plugin.

Then, open `target/generated-sources/openapi/src/` folder in _pia-labs-typescript-client_ submodule to see what it generated.

#### 2.2 Build the generated client

The plugin generates source code as a Node.js package written in Typescript. We're going to add the package as a dependency of our _pia-labs-react-ui_ React app. However, before doing so, we must compile the generated code from Typescript to JavaScript.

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
npm install ..\pia-labs-typescript-client\target\generated-sources\openapi\
```

Now, you can create an instance of the generated `RoomsApi` class and use it to load some data from the REST API:

```javascript
import { Configuration, RoomsApi } from "pia-labs-typescript-client";

// ...

const basePath = 'http://localhost:8080/pia-labs/spring';
const configuration = new Configuration({ basePath });
const roomsApi = new RoomsApi(configuration);

roomsApi.listRooms({ name: 'default' })
	.then((rooms) => console.log(rooms));
```

### 3. Configure CORS

CORS (_Cross Origin Resource Sharing_) is a browser feature preventing client-side apps running on a different domain (therefore cross-origin) from accessing server resources. By default, browsers block our client-side app running at `localhost:3000` from accessing data using WS API running at `localhost:8080`.

Configure the Spring app to allow CORS for WS API from `localhost:3000` origin by extending the `WebAppConfig` configuration class:

```java
@Override
public void addCorsMappings(CorsRegistry registry) {
	registry.addMapping("/v1/**")
			.allowedOrigins("http://localhost:3000");

	registry.addMapping("/graphql")
			.allowedOrigins("http://localhost:3000")
			.allowedMethods(HttpMethod.POST.name());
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
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import App from "./App";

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

### 5. Implement base layout and use it for _index_ page listing available chat rooms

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

Same principle applies to client-side apps too. We shouldn't call methods of the generated `RoomsApi` class directly from components but rather:

1. define domain objects as Typescript types in `types.ts` file (see [commit d805c9c](https://github.com/fidransky/kiv-pia-labs/commit/d805c9c71a1daf7002b1d42feb48e1f479e72d51))
2. create a service layer calling `RoomsApi` methods and mapping value objects (_VOs_) to domain objects in `RoomService.ts` file (see [commit b062195](https://github.com/fidransky/kiv-pia-labs/commit/b0621958659342590cf9f3bbaf864dd97cb82be0))

Then, we use the newly created `RoomService` in our `Index` function component (see [commit b58f5e3](https://github.com/fidransky/kiv-pia-labs/commit/b58f5e31699a320845bf31a7e47f127c33c87f01)).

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
	schema: '../pia-labs-web/src/main/resources/graphql/api.graphqls',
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

Implement `GraphQLClient` and `GraphQLMappers` (see [commit 5c0561e](https://github.com/fidransky/kiv-pia-labs/commit/5c0561e8faf50b76a53660c7fdb46e46c21144c4)).

Use `GraphQLClient` in `RoomService` to load chat rooms list using GraphQL API instead of REST API (see [commit cc4348f](https://github.com/fidransky/kiv-pia-labs/commit/cc4348fe9e4ab92da489df0b9a3a35935e372a06)).

### 8. Implement _create room_ page allowing users to create a new chat room

(see example result [here](https://github.com/fidransky/kiv-pia-labs/commit/468c08062c17e7051e279e0aaa34176b8cce422f))

### 9. Implement _view room_ page showing sent messages and allowing users to send a new message

(see example result [here](https://github.com/fidransky/kiv-pia-labs/commit/f8a29902b9209f1f15c2128c1e11df2a9e60b6e5))

## Sources

- https://gomakethings.com/spas-were-a-mistake/
- https://reactjs.org/docs/getting-started.html
