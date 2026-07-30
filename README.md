<h1>GraphQL Practice</h1>

<p>
A backend project created to learn and practice GraphQL by building a GraphQL API around data from my previous Kanri-Mono Capstone Project.
</p>

<p>
The project gave me hands-on experience creating GraphQL schemas, defining custom types, building resolvers, querying data, and integrating GraphQL with an Express server.
</p>

<p>
<a href="https://graph-ql-practice-nine.vercel.app/graphql">View Live GraphQL API</a>
</p>

<h2>Purpose</h2>

<p>
GraphQL Practice was created as a hands-on learning project after completing the Kanri-Mono Capstone Project.
</p>

<p>
Rather than creating another REST API, I reused data from the existing application to explore how GraphQL handles schemas, queries, resolvers, arguments, and structured responses.
</p>

<p>
The project helped me better understand the differences between REST and GraphQL while giving me experience building and deploying a GraphQL server.
</p>

<h2>Technologies</h2>

<p>JavaScript</p>
<p>Node.js</p>
<p>GraphQL</p>
<p>Apollo Server</p>
<p>Express.js</p>
<p>CORS</p>
<p>Dotenv</p>
<p>Nodemon</p>
<p>Vercel</p>

<h2>GraphQL Schema</h2>

<p>
The API defines GraphQL types used to represent users and Kanri-Mono game statistics.
</p>

<h3>User</h3>

<p>
The User type represents basic account information.
</p>

```graphql
type User {
    id: ID!
    username: String
    email: String
    createdAt: String
}
```

<h3>Mono Data</h3>

<p>
MonoData represents the current statistics of a user's virtual pet.
</p>

```graphql
type MonoData {
    health: Int!
    hunger: Int!
    cleanliness: Int!
    happiness: Int!
    exp: Int!
}
```

<h3>Mono Stats</h3>

<p>
MonoStats associates Kanri-Mono statistics with a specific user.
</p>

```graphql
type MonoStats {
    id: ID
    userID: Int
    monoData: [MonoData]
}
```

<h2>Queries</h2>

<p>
The API provides several GraphQL queries for retrieving user information and Kanri-Mono data.
</p>

<h3>Get All Users</h3>

```graphql
query {
    users {
        id
        username
        email
        createdAt
    }
}
```

<h3>Get User By ID</h3>

```graphql
query {
    user(id: 1) {
        id
        username
        email
    }
}
```

<h3>Get Kanri-Mono Data By User</h3>

```graphql
query {
    userMonoData(userID: 1) {
        id
        userID
        monoData {
            health
            hunger
            cleanliness
            happiness
            exp
        }
    }
}
```

<h2>Functionality</h2>

<p>
The GraphQL server exposes user and Kanri-Mono data through a structured GraphQL schema.
</p>

<p>
Resolvers allow clients to retrieve all users, search for a specific user by ID, and retrieve Kanri-Mono statistics associated with a specific user.
</p>

<p>
Clients can choose which fields they want returned, allowing requests to retrieve only the data needed instead of receiving a predetermined response structure.
</p>

<h2>Related Project</h2>

<p>
The data used in this project originates from Kanri-Mono, a collaborative virtual pet application developed as my bootcamp capstone project.
</p>

<p>
My primary contribution to Kanri-Mono focused on backend development, including working with Node.js, Express, Sequelize, PostgreSQL, authentication, and application data.
</p>

<p>
<a href="https://github.com/Jrock474/Capstone_Project">View Kanri-Mono on GitHub</a>
</p>

<h2>Development</h2>

<p>
Fork the repository using the <b>Fork</b> button at the top of the GitHub repository page.
</p>

<p>
<a href="https://github.com/Jrock474/GraphQL-Practice">Fork GraphQL Practice on GitHub</a>
</p>

<p>
After creating your fork and opening the project locally, navigate to the server directory:
</p>

```bash
cd GraphQL-Practice/server
```

<p>Install the required dependencies:</p>

```bash
npm install
```

<p>Start the development server:</p>

```bash
npm start
```

<p>
The local GraphQL server runs on port 4000.
</p>

```text
http://localhost:4000
```

<h2>What I Learned</h2>

<p>
This project gave me hands-on experience with several fundamental GraphQL concepts, including schemas, custom types, resolvers, queries, arguments, required fields, nested data, and GraphQL introspection.
</p>

<p>
It also gave me additional experience building an API layer with Node.js and Express while working with data originating from an existing application.
</p>

<p>
Using an existing project as the data source allowed me to focus specifically on understanding GraphQL and how it can be incorporated into a backend architecture.
</p>

<h2>Links</h2>

<p>GitHub: https://github.com/Jrock474/GraphQL-Practice</p>

<p>Live GraphQL API: https://graph-ql-practice-nine.vercel.app/graphql</p>

<p>Kanri-Mono: https://github.com/Jrock474/Capstone_Project</p>

