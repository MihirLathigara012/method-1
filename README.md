# Set Up Git and GitHub

## Git vs. GitHub

**Git:** Works on your local system (e.g., PDF stored on mobile).

**GitHub:** Works online and requires an internet connection (e.g., PDF stored on Google Drive).

## 1. Git Setup

### Step 1: Download Git
- Download Git from https://git-scm.com/
- Open Git Bash.

### Step 2: Configure Git

Run the following commands:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 2. Upload Project to GitHub

### Step 1: Create a Repository
1. Open GitHub.
2. Create a new repository.
3. Keep **Add a README file** OFF.
4. Click **Create repository**.
5. Copy the repository link.

### Step 2: Open Terminal in Your Project Folder

Run the following commands:

**1. Initialize Git**

```bash
git init
```

**2. Connect Local Project to GitHub**

```bash
git remote add origin <repository-link>
```

**3. Add All Files and Folders**

```bash
git add .
```

**4. Commit Changes**

```bash
git commit -m "Initial commit"
```

**5. Push Code to GitHub**

```bash
git branch -M main
git push -u origin main
```

---

## 3. Practical Task

### Step 1: Clone the Repository

```bash
git clone <repository-link>
```

### Step 2: Modify the Project

1. Delete the `assets` folder.
2. Delete the `app.css` file.
3. Modify `App.jsx` and write:

```jsx
Welcome to home page
```

4. Move all CSS code into `index.css`.

### Step 3: Upload Changes to GitHub

**1. Add all changes**

```bash
git add .
```

**2. Commit changes**

```bash
git commit -m "Complete task"
```

**3. Push changes to GitHub**

```bash
git push origin main
```