State Management in React

State is the engine of the React app, since state only updates the UI

## React Native state management - hooks
## Indirect state managers - React query
* `data-fetching library` for web applications, but in more technical terms, it makes fetching, caching, synchronizing and updating server state 

### 3 core concepts of React Query:

* [Queries](https://tanstack.com/query/latest/docs/framework/react/guides/queries)
* [Mutations](https://tanstack.com/query/latest/docs/framework/react/guides/mutations)
* [Query Invalidation](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation)

### challenges in server-state
* Caching... (possibly the hardest thing to do in programming)
* Deduping multiple requests for the same data into a single request
* Updating "out of date" data in the background
* Knowing when data is "out of date"
* Reflecting updates to data as quickly as possible
* Performance optimizations like pagination and lazy loading data
* Managing memory and garbage collection of server state
* Memoizing query results with structural sharing

## How React Query works
* When a component using useQuery mounts, React Query checks if the query key exists in the cache and is still valid (not expired).
* If the data is cached and valid, React Query returns the cached data to the component without making a network request.
* If the data is not cached or expired, React Query executes the query function to fetch data from the server. Once the data is fetched, it updates the cache with the new data.
* Mutations triggered by useMutation update the server-side data and automatically update related query results in the cache, ensuring that components always display up-to-date data.

```jsx

import {
  QueryClient,
  QueryClientProvider,
  useQuery,
} from '@tanstack/react-query'
const queryClient = new QueryClient()
export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Example />
    </QueryClientProvider>
  )
}
function Example() {
  const { isPending, error, data } = useQuery({
    queryKey: ['repoData'],
    queryFn: () =>
      fetch('https://api.github.com/repos/TanStack/query').then((res) =>
        res.json(),
      ),
  })
  if (isPending) return 'Loading...'
  if (error) return 'An error has occurred: ' + error.message
  return (
    <div>
      <h1>{data.name}</h1>
      <p>{data.description}</p>
      <strong>👀 {data.subscribers_count}</strong>{' '}
      <strong>✨ {data.stargazers_count}</strong>{' '}
      <strong>🍴 {data.forks_count}</strong>
    </div>
  )
}

```
### Redux