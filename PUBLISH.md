# Publish

```powershell
gh auth login
cd "C:\Users\KOKA\Desktop\Github Design\portfolios\barcode-automation"
git init
git add -A
git commit -m "Add barcode automation portfolio showcase"
gh repo create barcode-automation-portfolio --public --source=. --remote=origin --push `
  --description "Warehouse barcode matching & ops automation — portfolio docs only."
gh repo edit erayakbayy/barcode-automation-portfolio `
  --add-topic automation --add-topic warehouse --add-topic google-apps-script --add-topic nodejs --add-topic portfolio
```
