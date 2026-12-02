# 💩 Hold Your Poop
> A stupid game where you try not to poop your pants!

## Authorship
- Author: Yuto Nakashima
- GitHub: https://github.com/yuto-nkc0621
- Date: October 2026
- Version: 1.0

## User Story
- **As a** bored college student,
- **I want** to play a stupid game,
- **So that** I can have fun.

## Narrative
Hold Your Poop is a simple web game where players try not to poop their pants.

Click HOLD to increase your score, but be careful! Every click comes with a chance of pooping your pants.

Reach 90% to win!

## About the App

### Game Planning
- [Game Ideas](https://github.com/yuto-nkc0621/hold-your-poop-game/issues/1)
- [Wireframe](https://github.com/yuto-nkc0621/hold-your-poop-game/wiki/Game-Wireframe)

### Directory Structure

```text
hold-your-poop-game/
├── index.html
├── README.md
├── pages/
│   └── full.html
└── assets/
    ├── css/
    │   └── style.css
    └── js/
        ├── game.js
        └── full.js
```

### Technologies and Tools
- HTML5
- CSS3
- JavaScript
- jQuery
- jQuery UI
- Bootstrap 5
- Bootstrap Icons
- sessionStorage
- VS Code
- GitHub
- GitHub Pages

### Code Example

The HOLD button increases the poop level and score.

```javascript
$('#hold').on('click', () => {
    if (playing === true) {
        poopLevel += 10;
        score += 10;

        $('#poopLevel').text(poopLevel);
        $('#score').text(score);
    }
});
```

### Validation and Accessibility

**Nu HTML Validator**
- Concept Version: Not recorded
- Full Game: Not recorded

**Lighthouse Results (Concept Version)**
- Performance: 100
- Accessibility: 63
- Best Practices: 100
- SEO: 90

**Lighthouse Results (Full Version)**
- Not tested yet

### Sprint 99

Future improvements for Hold Your Poop:

- [Add Sound Effects](https://github.com/yuto-nkc0621/hold-your-poop-game/issues/2)
- [Add Random Events](https://github.com/yuto-nkc0621/hold-your-poop-game/issues/3)
- [Add Extreme Mode](https://github.com/yuto-nkc0621/hold-your-poop-game/issues/4)

## ECHO Deployment

### Application Links

- [GitHub Repository](https://github.com/yuto-nkc0621/hold-your-poop-game)
- [GitHub Pages](https://yuto-nkc0621.github.io/hold-your-poop-game/)
- [GCP Deployment](http://136.111.218.21)
- GCP External IP: 136.111.218.21

### Deployment Summary

The application will be deployed to a Google Cloud Compute Engine
VM running Debian Linux and Nginx.

### Linux Commands

- `git clone`: Clones the GitHub repository onto the VM.
- `sudo cp -a`: Copies application files to the Nginx document root.
- `curl -I`: Tests the web server's HTTP response headers.

[View Sprint 99](https://github.com/yuto-nkc0621/hold-your-poop-game/milestones)

### Play the Game

- [Concept Version](https://yuto-nkc0621.github.io/hold-your-poop-game/)
- [Full Game](https://yuto-nkc0621.github.io/hold-your-poop-game/pages/full.html)

- ## SSH Access Verification

I successfully connected to my GCP VM from my local Windows
computer using SSH key authentication through PowerShell.

My public SSH key is configured through GCP VM metadata.

- [SSH Verification Issue #5](https://github.com/yuto-nkc0621/hold-your-poop-game/issues/5)
