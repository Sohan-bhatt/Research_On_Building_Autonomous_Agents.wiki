# GitHub Wiki Setup

This folder contains pages prepared for your GitHub Wiki.

## 1) Enable Wiki in GitHub

Repository -> Settings -> Features -> check `Wikis`.

## 2) Clone wiki repo

```bash
git clone https://github.com/Sohan-bhatt/Research_On_Building_Autonomous_Agents.wiki.git
cd Research_On_Building_Autonomous_Agents.wiki
```

## 3) Copy prepared pages

Copy these files from `my-notes/wiki/` into the wiki clone:

- `Home.md`
- `Current Problem.md`
- `_Sidebar.md`

## 4) Commit and push wiki

```bash
git add .
git commit -m "Initialize wiki pages"
git push origin master
```

## Notes

- Wiki pages are separate from your main repo branch.
- Update wiki by editing `.wiki.git` repo and pushing again.
