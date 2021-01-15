Error:

```
! [remote rejected] main -> main (push declined due to email privacy restrictions)
```

Do the basic following:
```
git config --global user.email “YOUR_EMAIL_ADDRESS_HERE@users.noreply.github.com”
# Optional: git rebase -i
git commit --amend --reset-author
# Optional: git rebase --continue
git push
```