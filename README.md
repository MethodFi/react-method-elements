# react-method-elements

> [!WARNING]
> **Legacy SDK — Superseded by Method Opal**
>
> Method Elements has been superseded by **Method Opal**, Method's current drop-in UI SDK for credential-free account connectivity, identity verification, and payments.
>
> - **React SDK:** `npm install @methodfi/opal-react`
> - **Opal Quickstart:** https://docs.methodfi.com/opal/quickstart
> - **Opal Overview:** https://docs.methodfi.com/opal/overview

[![NPM](https://img.shields.io/npm/v/react-method-elements.svg)](https://www.npmjs.com/package/react-method-elements)

## Introduction
Official react components for Method. See [Method Elements reference](https://docs.methodfi.com/elements/overview)
to learn more.

## Install

```bash
npm install --save react-method-elements
```

## Usage

```jsx
import React from 'react';
import { useMethod } from 'react-method-elements';
import './App.css';

function App() {
  const myAPI = {
    createElementToken: async (options) => {
      // Request for an element token from the
      // Method API (POST /elements/token)
      // through your backend server.

      return 'pk_elem_123456789';
    },
  };

  const method = useMethod({
    env: 'dev', // (dev / sandbox / production)
    onEvent: (payload) => {},
    onSuccess: (payload) => {},
    onError: (payload) => {},
    onExit: (payload) => {},
    onOpen: (payload) => {},
  });

  // Ensure method is loaded.
  if (!method) return null;

  const onClick = async () => {
    const token = await myAPI.createElementToken({});
    method.open(token);
  };

  return (
    <div className="App">
      <header className="App-header">
        <button onClick={onClick}>
          Open Element
        </button>
      </header>
    </div>
  );
}

export default App;
```
