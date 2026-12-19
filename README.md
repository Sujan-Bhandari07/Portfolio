<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=240&section=header&text=My%20First%20Portfolio&fontSize=54&fontColor=ffffff&fontAlignY=38&animation=twinkling&desc=React%20%C2%B7%20React%20Three%20Fiber%20%C2%B7%20GSAP&descSize=20&descAlignY=60" alt="My First Portfolio"/>

<a href="https://github.com/Sujan-Bhandari07/portfolio-v1">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00C2FF&center=true&vCenter=true&width=760&height=45&lines=My+very+first+portfolio+website;3D+scenes+with+React+Three+Fiber;Smooth+animations+with+GSAP;Static+content%2C+no+backend" alt="Typing animation"/>
</a>

<br/>

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/React_Three_Fiber-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-0AE448?style=for-the-badge&logo=greensock&logoColor=black)
![Static Content](https://img.shields.io/badge/Content-Static-F59E0B?style=for-the-badge)
![Status: Archived](https://img.shields.io/badge/status-first%20version-8B5CF6?style=for-the-badge)

<br/>

[About](#about) · [Features](#features) · [Tech Stack](#tech-stack) · [Getting Started](#getting-started) · [Project Structure](#project-structure) · [What I Learned](#what-i-learned)

</div>

<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider"/>
</p>

## About

This is my **first portfolio website**, where I started exploring creative front-end development. It combines **React**, **React Three Fiber** for 3D visuals, and **GSAP** for animation. All the content (projects, skills, and personal details) is **static**, written directly in the code, so there is no backend or database.

It is kept here as a record of where I started. My newer work lives in my other repositories.

## Features

- Interactive 3D scene built with React Three Fiber
- Smooth, timeline-based animations with GSAP
- Static content for projects, skills, and contact details
- Responsive layout

> [!NOTE]
> Edit this list to match the sections and effects your portfolio actually has, such as scroll animations, a custom cursor, or a loading screen.

## Tech Stack

<table>
  <tr>
    <td><b>Library</b></td>
    <td><img src="https://skillicons.dev/icons?i=react,vite&theme=dark" alt="React and Vite"/></td>
  </tr>
  <tr>
    <td><b>3D</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=threejs&theme=dark" alt="Three.js"/>
      <img src="https://img.shields.io/badge/React_Three_Fiber-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="React Three Fiber" height="40"/>
    </td>
  </tr>
  <tr>
    <td><b>Animation</b></td>
    <td><img src="https://img.shields.io/badge/GSAP-0AE448?style=for-the-badge&logo=greensock&logoColor=black" alt="GSAP" height="40"/></td>
  </tr>
  <tr>
    <td><b>Styling</b></td>
    <td><img src="https://skillicons.dev/icons?i=html,css&theme=dark" alt="HTML and CSS"/></td>
  </tr>
  <tr>
    <td><b>Tools</b></td>
    <td><img src="https://skillicons.dev/icons?i=git,github,vscode&theme=dark" alt="Tools"/></td>
  </tr>
</table>

<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider"/>
</p>

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Sujan-Bhandari07/portfolio-v1.git
cd portfolio-v1
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

## Project Structure

```text
portfolio-v1/
├── public/
│   └── models/            # 3D models and textures
├── src/
│   ├── components/        # UI sections and 3D components
│   ├── data/              # Static content (projects, skills)
│   ├── App.jsx
│   └── main.jsx
├── index.html
└── package.json
```

> [!NOTE]
> Adjust the folder names to match your actual project.

## How the Content Works

There is no API call anywhere. The projects and skills are stored in plain JavaScript files and rendered by React:

```js
// src/data/projects.js
export const projects = [
  {
    title: "Project Name",
    description: "A short description of the project.",
    link: "https://example.com",
  },
];
```

To update the portfolio, edit the data file and redeploy.

## What I Learned

- Building 3D scenes with React Three Fiber (canvas, meshes, lights, and camera)
- Syncing GSAP animations with React using `useEffect` and cleanup
- Structuring a React project around static data
- Handling performance and responsiveness with 3D content

## Contributing

This is a personal project, but feedback and suggestions are welcome. Open an issue or a pull request.

## License

No license has been specified for this repository.

<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider"/>
</p>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=14&duration=4000&pause=1500&color=94A3B8&center=true&vCenter=true&width=480&height=30&lines=Where+it+all+started.;Made+by+Sujan+Bhandari" alt="Footer"/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=110&section=footer&animation=twinkling" alt="Footer wave"/>

</div>