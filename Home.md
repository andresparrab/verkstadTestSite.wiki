# Deploying a Vite React App to GitHub Pages Using pnpm

This guide covers all the steps needed to deploy a **Vite React app** using **pnpm** to **GitHub Pages**.

## 1. Configure `vite.config.ts`
Modify the `vite.config.ts` file to include the correct `base` path for GitHub Pages:
```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import path from "path"
import tailwindcss from "@tailwindcss/vite"

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
  base: "/verkstadTestSite/" // Ensure this matches your GitHub Pages repo name
})
```
## 2. Install gh-pages:
Use pnpm to install the deployment package:
```sh
pnpm add gh-pages
```
## 3. Update `package.json`
Modify the `package.json` file to include the correct `deployment` commands for GitHub Pages in the scripts section:

```json
"scripts":{    
  "predeploy": "pnpm run build",
  "deploy": "gh-pages -d dist"
}
```
## 4. Commit and Push Changes
Now, add and commit everything:
```sh
git add .
git commit -m "Configured Vite React app for GitHub Pages"
git branch -M main
git remote add origin https://github.com/your-username/your-repo-name.git # Replace with actual repo URL
git push -u origin main
```
## 5. Use pnpm build the project before deployment:
```sh
pnpm run build
```
## 6. Deploy to github pages
```sh
pnpm run deploy
```
## 7. Enable GitHub Pages:
    Go to your repository on GitHub.
    Click Settings > Pages.
    Under Branch, select my-custom-branch (or whatever name you used).
    Save changes.

## 7. Finally navigate to your website
https://andresparrab.github.io/verkstadTestSite/