# LinkVault

> Organize your digital life, one link at a time.

LinkVault is a minimalist, privacy-focused bookmark manager that runs entirely in your browser. Unlike standard browser bookmarks, LinkVault focuses on hierarchy and context, allowing you to attach detailed notes and annotations to every link you save.

## Tech Stack

*   **Framework:** React + Vite
*   **Styling:** Tailwind CSS
*   **Components:** shadcn/ui
*   **State Management:** Zustand
*   **Persistence:** LocalStorage (Client-side only)
*   **Icons:** Lucide React

## Features

*   📂 **Hierarchical Folders:** Create deeply nested folder structures to organize resources.
*   📝 **Annotations:** Add rich comments and notes to any bookmark.
*   🔍 **Instant Search:** Filter through your library by title, URL, or your own notes.
*   🔒 **Private:** All data is stored locally in your browser. No external servers.
*   💾 **Backup:** Easy JSON import/export to keep your data safe.
*   🌙 **Dark Mode:** Fully responsive UI with theme support.

## Getting Started

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd linkvault
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Run the development server:**
    ```bash
    npm run dev
    ```

4.  Open `http://localhost:5173` in your browser.

## Documentation

*   [Task List](./TASKLIST.md) - Track project progress.
*   [Learnings](./LEARNINGS.md) - Documentation of technical decisions and solutions.
*   [Dev Rules](./.dev0/RULES.md) - Coding standards and guidelines.