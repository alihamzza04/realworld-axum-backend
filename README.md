# RealWorld Axum Backend

A Rust backend API built with Axum framework, implementing the RealWorld specification.

## Features

- Async web server using Axum
- PostgreSQL database with SQLx
- Health check endpoint with database connectivity
- Environment-based configuration

## Prerequisites

- Rust 2024 edition
- PostgreSQL database
- `.env` file with `DATABASE_URL`

The server will start on `http://localhost:3000`.

## API Endpoints

- `GET /health` - Health check endpoint that verifies database connectivity

## Project Structure

- `src/main.rs` - Application entry point and server setup
- `src/handlers/` - Request handlers
- `src/state.rs` - Application state management
