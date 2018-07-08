# Setting up a data provider

- Clone this repository
```
git clone https://github.com/org-arl/netiquette-dashboard.git
```
- Create a branch for the data provider (replace `name` by some name you desire)
```
git branch name
git checkout name
```
- Ensure that appropriate credentials are saved:
```
git config --global user.name "Netiquette"
git config --global user.email "netiquette@arl.nus.edu.sg"
git config --global push.default simple
git config credential.helper store
```
- Push the newly created branch (you'll need to enter credentials the first time you do this)
```
git push --set-upstream origin name
```
- Now setup your cronjob to:
  1. create/update appropriate data files in the `data` directory,
  2. add the file(s) to the repository: `git add filename` (replace `filename` by the correct one),
  3. commit the file(s): `git commit -m "data update"`, and
  4. do a `git push`

That's it!