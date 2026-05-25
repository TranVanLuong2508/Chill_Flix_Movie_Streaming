# 🍿 Chill-Flix Movie Streaming Application

> A Comprehensive Microservices-based Platform for Movie Streaming, Management, and Content Discovery.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Architecture](https://img.shields.io/badge/architecture-Microservices-orange)
![Tech Stack](https://img.shields.io/badge/Tech-Next.js%20%7C%20NestJS-success)

## 📖 Overview

This repository acts as the **Meta-Repo** (Central Documentation and Structure) for the ChillFlix Platform Ecosystem.
The system provides a seamless movie streaming experience for end-users, along with a powerful content management dashboard for administrators to manage video content, categories, and users.

---

## 🏗️ System Architecture

The project is structured into independent frontend applications and backend core services.

```mermaid
graph TD
    %% Users
    Client[Client App\nNext.js]
    Admin[Admin Dashboard\nNext.js]

    %% Main Backend Gateway / API
    Backend[Backend Core Services\nNestJS]

    %% Databases
    DB_Core[(Database)]
    ES[(Search Engine\nElasticsearch)]

    %% Connections
    Client <--> Backend
    Admin <--> Backend

    Backend <--> DB_Core
    Backend <--> ES
```

---

## 🧩 Repositories (Microservices) Structure

This meta-repo contains the source codes for both the frontend (Client, Admin) and backend services.

### 🖥️ Frontend (FE)

| Service                                                                        | Tech Stack            | Description                                                                  | Location                                                         |
| ------------------------------------------------------------------------------ | --------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **[ChillFlix Client](https://github.com/TranVanLuong2508/ChillFlix_Frontend)** | Next.js, Tailwind CSS | The main web application for end-users to browse and stream movies.          | [GitHub](https://github.com/TranVanLuong2508/ChillFlix_Frontend) |
| **[ChillFlix Admin](https://github.com/TranVanLuong2508/ChiillFlix_Admin)**    | Next.js, Tailwind CSS | Administrative dashboard for managing movies, users, and content categories. | [GitHub](https://github.com/TranVanLuong2508/ChiillFlix_Admin)   |

### ⚙️ Backend Services (BE)

| Service                                                                        | Tech Stack            | Description                                                                                | Location                                                        |
| ------------------------------------------------------------------------------ | --------------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| **[ChillFlix Backend](https://github.com/TranVanLuong2508/ChillFlix_Backend)** | NestJS, Elasticsearch | The main API gateway handling authentication, movie metadata, and high-performance search. | [GitHub](https://github.com/TranVanLuong2508/ChillFlix_Backend) |

---

## ✨ Core Features

1. **Movie Streaming & Browsing:** Browse movies by categories, view details, and enjoy a seamless streaming experience.
2. **High-Performance Search:** Robust and fast search capabilities powered by Elasticsearch for finding movies instantly.
3. **Content Management System:** Dedicated admin dashboard for managing metadata, uploading content, and controlling platform users.
4. **Modern UI/UX:** Responsive, performant, and beautifully designed interfaces using Next.js and Tailwind CSS.

---

## 🛠️ Tech Stack Summary

- **Frontend:** React, Next.js, TypeScript, Tailwind CSS, Shadcn UI.
- **Backend:** Node.js, NestJS, TypeScript.
- **Infrastructure & Tools:** Docker, Elasticsearch.

---

## 🚀 Getting Started

To run the entire ecosystem locally, please refer to the `README.md` files located in each individual service directory.

To clone this repository and all its submodules, run:

```bash
git clone --recurse-submodules <this-repo-url>
```

If you have already cloned the repository without submodules, you can initialize and update them by running:

```bash
git submodule update --init --recursive
```

_Note: You will need Docker installed to spin up the required databases and caching layers (like Elasticsearch) easily._
