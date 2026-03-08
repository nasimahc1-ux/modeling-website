# Deploy to GitHub & Vercel

## 1. Install Git (if needed)

If you see an xcode-select error, install Xcode Command Line Tools:
```bash
xcode-select --install
```

## 2. Push to GitHub

Create a new repository on GitHub named `modeling-website` (or your preferred name), then run:

```bash
cd "/Users/nasimahcurry/Desktop/MODELING WEBSITE"

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Nasimah Curry modeling website with course store"

# Add your GitHub repo (replace YOUR_USERNAME with your GitHub username and use your own token)
git remote add origin https://YOUR_GITHUB_TOKEN@github.com/YOUR_USERNAME/modeling-website.git

# Push
git branch -M main
git push -u origin main
```

**Important:** Replace `YOUR_USERNAME` with your actual GitHub username. If your repo has a different name, use that instead of `modeling-website`.

## 3. Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **Add New Project**
3. Import your `modeling-website` repository
4. Vercel will auto-detect it as a static site—click **Deploy**
5. Your site will be live at `your-project.vercel.app`

## 4. Security Note

**Revoke your GitHub token** after pushing! It was shared in this chat. Go to GitHub → Settings → Developer settings → Personal access tokens → Revoke the token, then create a new one for future use.
