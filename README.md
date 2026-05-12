# Qian Zhang Personal Homepage

This is a static GitHub Pages homepage for Qian Zhang / 张乾.

## Files

```text
.
├── index.html
├── assets/
│   ├── css/styles.css
│   ├── images/avatar.jpg
│   ├── images/profile.jpg
│   └── files/cv-qian-zhang.pdf
└── README.md
```

## Deploy with GitHub Pages

1. Create a public GitHub repository named:

```text
YOUR_GITHUB_USERNAME.github.io
```

2. Upload all files in this folder to the repository root.

3. Open `Settings → Pages` and choose:

```text
Source: Deploy from a branch
Branch: main
Folder: /root
```

4. Visit:

```text
https://YOUR_GITHUB_USERNAME.github.io
```

## Update content

Most homepage content is in `index.html`.

Common edits:

- Change email: search for `qianz@tju.edu.cn`.
- Add GitHub/ORCID/DBLP links: edit the `Contact` card and hero buttons.
- Add code links: in each publication block, add a link inside `<div class="links">`.
- Remove public CV: delete `assets/files/cv-qian-zhang.pdf` and remove the `CV` button in `index.html`.
- Add a domain: create a file named `CNAME` in the root directory with your domain, e.g. `zhangqian.top`.

## Notes

Two publication entries are intentionally marked as `To update` because no official public paper page was found during the initial setup:

- EgoRoC: Towards Egocentric Robotic Control via Task-Agnostic Visual Alignment
- Write Where It Matters: Policy-Guided Watermarks for 3D Gaussian Splatting

Update their authors, venues, and links once official pages are available.
