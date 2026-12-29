# My Portfolio

**[View on GitHub](https://github.com/Tsquash/Portfolio)**

I built this website to archive and share both my ECE projects and creative work in one place. It boots into an interactive desktop-like UI where you can open folders, move windows around, and explore the projects and media I have created. There are even a few fun features hidden in the site :^)

![The portfolio's Macintosh-inspired UI](desktop.png)

The interface is inspired by the classic Macintosh System 3.0 desktop. The site is built with HTML, CSS, and JavaScript in a Agent-first workflow. Projects and media albums are automatically generated from folders added to the repository, which makes updating the site as easy as adding a folder with either a project description or photos.

# Features
- Dynamic projects archive folder 
    - Projects are added simply by including a folder and `project.md` to `assets/Projects/`. Information, links, and images can be included in the projects "file".
- Dynamic photos and media folder
    - Photo albums are added in a similar way to projects, but added to `assets/Photos` instead. The structures for both are generated for the site via `photo-albums.js` and `projects.js` before updating the site. 
- Resume and Welcome blurb windows
- Social media links as desktop icons
- Note Print receipt printing app
    - Note print lets anyone type out up to 1000 characters and send it to my physical receipt printer to print. The system uses Cloudflare Turnstile to verify submissions, a Cloudflare Worker and D1 database to relay messages, and a Raspberry Pi to retrieve and print them.

![The Note print app's UI](note-print.png)