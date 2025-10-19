# 🔒 Git Security & Commit Guidelines

## ✅ Security Status: PROTECTED

All sensitive data is properly protected in `.gitignore`

---

## 🛡️ What's Protected

### Environment Variables
- ✅ `.env` files (all variants)
- ✅ `.env.local`, `.env.production`, etc.
- ✅ Any file ending in `.env`

### API Keys & Credentials
- ✅ Files with `*api-key*`, `*apikey*`, `*api_key*`
- ✅ Files with `*credentials*`
- ✅ Files with `*asgardeo*`, `*stripe*`, `*paypal*`, `*google-maps*`
- ✅ `config/secrets.json`
- ✅ `config/production.json`

### Certificates & Keys
- ✅ `*.key`, `*.pem`, `*.p12`, `*.pfx`
- ✅ `*.crt`, `*.cert`, `*.csr`
- ✅ `*.jks`, `*.keystore`, `*.truststore`

### Cloud Credentials
- ✅ AWS credentials (`.aws/`)
- ✅ GCP credentials (`gcp-credentials.json`, `service-account.json`)
- ✅ Azure credentials (`.azure/`)

### Database Files
- ✅ `*.db`, `*.sqlite`, `*.sqlite3`
- ✅ `*.sql`, `*.backup`, `*.dump`, `*.bson`

### Build Artifacts
- ✅ `node_modules/` (dependencies)
- ✅ `.next/` (Next.js build)
- ✅ `dist/`, `build/`, `out/`
- ✅ Binary files (`*.exe`, `*.dll`, etc.)

### IDE & OS Files
- ✅ `.vscode/`, `.idea/`, `.DS_Store`, `Thumbs.db`

---

## 📊 GitHub Commit Limits

### ✅ **Number of Commits: UNLIMITED**
GitHub has **NO limit** on the number of commits you can make to a repository!

You can make:
- 10 commits ✅
- 100 commits ✅
- 1,000 commits ✅
- 10,000 commits ✅
- 100,000+ commits ✅

### ⚠️ **What DOES have limits:**

#### 1. **File Size Limits**
- **Recommended**: < 50 MB per file
- **Hard limit**: 100 MB per file
- **Warning at**: 50 MB
- **Rejected at**: 100 MB

#### 2. **Repository Size Limits**
- **Recommended**: < 1 GB total
- **Soft limit**: 5 GB (warning)
- **Hard limit**: None (but performance degrades)

#### 3. **Individual Push Size**
- **Recommended**: < 100 MB per push
- **Hard limit**: 2 GB per push (but discouraged)

#### 4. **Large File Storage (LFS)**
- Use Git LFS for files > 50 MB
- Free tier: 1 GB storage, 1 GB bandwidth/month
- Paid: Up to 50 GB storage

---

## 🚀 Best Practices

### ✅ DO:
1. **Commit often** - Small, focused commits
2. **Use meaningful messages** - "Add user authentication" not "fix stuff"
3. **Commit before breaks** - Save your work!
4. **Test before commit** - Make sure it works
5. **Review before push** - Check what you're pushing

### ❌ DON'T:
1. **Don't commit secrets** - Use `.env.example` instead
2. **Don't commit large files** - Use Git LFS or external storage
3. **Don't commit node_modules** - Always in .gitignore
4. **Don't commit build artifacts** - `.next/`, `dist/`, etc.
5. **Don't force push to main** - Especially in teams

---

## 📝 Commit Message Guidelines

### Format:
```
<type>: <subject>

<body (optional)>

<footer (optional)>
```

### Types:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting)
- `refactor:` - Code refactoring
- `test:` - Adding/updating tests
- `chore:` - Maintenance tasks

### Examples:
```bash
# Good ✅
git commit -m "feat: add user authentication with Asgardeo"
git commit -m "fix: resolve restaurant search pagination bug"
git commit -m "docs: update API documentation for user service"

# Bad ❌
git commit -m "update"
git commit -m "fix"
git commit -m "asdfasdf"
```

---

## 🔍 How to Check Before Committing

### 1. Check what you're about to commit:
```bash
git status
git diff
```

### 2. Review staged files:
```bash
git diff --staged
```

### 3. Make sure no secrets:
```bash
# Check for common secret patterns
git diff --staged | grep -i "password\|api.*key\|secret\|token"
```

### 4. Verify .gitignore is working:
```bash
# Should NOT show node_modules, .next, .env, etc.
git status
```

---

## 🎯 Your Current Project Status

### Protected Files (Won't be committed):
```
✅ node_modules/
✅ .next/
✅ .env files
✅ *.log files
✅ IDE configs (.vscode/, .idea/)
✅ OS files (.DS_Store, Thumbs.db)
✅ API keys and credentials
✅ Database files
✅ Certificates and keys
```

### Safe to Commit:
```
✅ Source code (.ts, .tsx, .go, .py, .bal)
✅ Configuration templates (.env.example)
✅ Documentation (.md files)
✅ Package files (package.json, go.mod)
✅ Git configs (.gitignore)
✅ Docker configs (docker-compose.yml, Dockerfile)
```

---

## 💡 Quick Commands

### Before First Commit:
```bash
# Initialize git (if not done)
cd repos/web-app
git init

# Check status
git status

# Add files
git add .

# Commit
git commit -m "feat: initial web app with Next.js and Tailwind"

# Add remote (your GitHub repo)
git remote add origin https://github.com/delivr-ballerina/web-app.git

# Push
git push -u origin main
```

### Daily Workflow:
```bash
# 1. Check what changed
git status

# 2. Review changes
git diff

# 3. Add files
git add .

# 4. Commit with message
git commit -m "feat: add restaurant detail page"

# 5. Push to GitHub
git push
```

---

## 🚨 If You Accidentally Commit Secrets

### Option 1: Remove from last commit (before push):
```bash
# Remove from staging
git reset HEAD <file-with-secret>

# Amend the commit
git commit --amend
```

### Option 2: If already pushed:
1. **Immediately** change the secret/password
2. Remove from git history:
```bash
# Remove file from all history
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch <file-with-secret>" \
  --prune-empty --tag-name-filter cat -- --all

# Force push (dangerous!)
git push origin --force --all
```
3. **Rotate/change the compromised credentials immediately!**

---

## ✅ Verification Checklist

Before every push, verify:

- [ ] No `.env` files (only `.env.example`)
- [ ] No API keys or passwords in code
- [ ] No `node_modules/` or build folders
- [ ] Commit message is clear
- [ ] Code has been tested
- [ ] No debug/console.log statements (or minimal)

---

**Last Updated**: October 19, 2025
**Project**: Delivr Platform
