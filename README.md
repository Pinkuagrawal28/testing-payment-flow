# Juspay Payment Flow Demo

This project is a demonstration of a multi-step payment process using a Svelte frontend and a backend API proxy.

## Description

The application showcases a payment flow with the following steps:
1.  **Choose Flow**: Select between an "Instant Pay" (guest) or "Pay & Save for Future" (returning customer) flow.
2.  **Create Customer**: For the returning customer flow, a customer is created in the system.
3.  **Create Payment**: A payment intent is created with a specified amount and currency.
4.  **Submit Details**: Collect and submit card and billing information.
5.  **Confirm Payment**: The payment is confirmed.
6.  **Success**: The payment is successfully processed.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

You will need to have the following software installed on your machine:

*   [Node.js and npm](https://nodejs.org/en/download/) (v18 or higher recommended)

### Setup

1.  **Clone the repository or download the zip file.**

2.  **Navigate to the project directory:**

    ```bash
    cd testing-payment-flow
    ```

3.  **Install dependencies:**

    This command will install all the necessary packages required for the project.

    ```bash
    npm install
    ```

4.  **Set up environment variables:**

    Create a `.env` file in the root of the project and add your Juspay API key:

    ```
    VITE_JUSPAY_API_KEY=your_api_key_here
    ```

    The application also requires a backend server running on `localhost:8080` to proxy API requests. The `vite.config.js` is configured to proxy requests from `/api` to the backend.

### Running the Application

To start the development server, run the following command:

```bash
npm run dev
```

This will start the application on `http://localhost:5173` (or the next available port).

## Available Scripts

In the project directory, you can run:

*   `npm run dev`: Runs the app in the development mode.
*   `npm run build`: Builds the app for production to the `dist` folder.
*   `npm run preview`: Serves the production build locally.

## Project Structure

```
/home/pinkuagrawal28/juspay/testing-payment-flow/
├───.env
├───.env.local
├───.gitignore
├───index.html
├───jsconfig.json
├───package-lock.json
├───package.json
├───README.md
├───simple-api-docs.md
├───svelte.config.js
├───vite.config.js
├───.vscode/
│   └───extensions.json
├───node_modules/...
├───public/
│   └───vite.svg
└───src/
    ├───app.css
    ├───App.svelte
    ├───main.js
    ├───assets/
    │   └───svelte.svg
    └───lib/
        └───Counter.svelte
```

## Dependencies

*   **svelte**: A radical new approach to building user interfaces.
*   **vite**: A fast frontend build tool.
*   **@sveltejs/vite-plugin-svelte**: Svelte plugin for Vite.