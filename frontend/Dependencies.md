On this page you will find an overview and description of the dependencies used in the frontend. These libraries offer different functions that are essential for the development of a web application. The main functions and purposes of each library are explained below.

## Tanstack Query
Tanstack Query is a powerful and flexible library for handling server-side state and asynchronous requests in JavaScript or TypeScript-based applications. By managing caching, synchronisation and status updates, Tanstack Query enables the seamless integration of data into your application while optimising performance through efficient loading and updating.

### Purpose of use
Facilitates the execution of HTTP requests, including fetching, caching and synchronisation of server-side data to ensure a smooth user experience.

### References
- [Tanstack Query Documentation](https://tanstack.com/query/latest/docs/framework/react/overview)

## Tanstack Router
Tanstack Router is a modern, powerful router for React applications. This router supports both static and dynamic routing and offers functions such as lazy loading, nested routing and automatic route matching based on the path and parameters in the URL.

### Purpose of use
Used for navigation and routing in order to display different views of the application depending on the URL.

### References
- [Tanstack Router Documentation](https://tanstack.com/router/latest/docs/framework/react/overview)

## Zustand
Zustand is a minimalistic yet powerful state management library for React. It is characterised by a simple API and a flexible approach to storing and updating application state. Zustand uses React Hooks to easily share and manage global state across components.

### Purpose of use
Used to save, update and access the global application state to enable consistent and efficient state management.

### References
- [Zustand Website](https://zustand-demo.pmnd.rs/)

## Zod
Zod is a TypeScript-first library for schema declaration and validation. It helps eliminate redundant type definitions by allowing you to define a validator once, from which Zod automatically infers the corresponding TypeScript type.

### Purpose of use
Used for schema declaration and form validation

### References
- [Zod Documentation](https://zod.dev/)

## React Hook Form
React Hook Form is a lightweight library for managing form state and validation in React. It optimizes performance by minimizing re-renders and provides easy integration with existing UI libraries.

### Purpose of use
Used for form handling by providing efficient state management and validation.

### References
- [React Hook Form Documentation](https://react-hook-form.com/docs)

## Leaflet
Leaflet is a leading open source JavaScript library for creating mobile, interactive maps. With a simple API and a wide range of functions, Leaflet enables the integration of detailed maps and location data into web applications. It supports features such as zoom, markers, popups and GeoJSON data. To use Leaflet in our system, we utilize React Leaflet, which provides seamless integration with React components.

### Purpose of use
Used to integrate an interactive map for visualizing location data. In this case, the map displays trees and tree clusters, allowing users to interact with the data. 

### References
- [Official Leaflet Website](https://leafletjs.com/)
- [React Leaflet](https://react-leaflet.js.org/)

## Other dependencies
This section lists additional dependencies that are used in the project but do not significantly impact the application's architecture. Their primary purpose is to simplify development tasks.

- [@splidejs/react-splide](https://splidejs.com/integration/react-splide/) for Slider
- [date-fns](https://date-fns.org/) for handling and displaying dates
- [immer](https://immerjs.github.io/immer/) for working with immutable states
- [lottie-react](https://lottiereact.com/) for using svg animations
- [lucide-react](https://lucide.dev/guide/packages/lucide-react) for using general icons
- [react-json-view](https://www.npmjs.com/package/react-json-view) for debugging purposes
- [recharts](https://recharts.org/en-US) for displaying data in graphs