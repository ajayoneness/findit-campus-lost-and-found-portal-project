# FindIt Campus: Lost and Found Portal for Colleges (Python Flask Project)

A Flask and SQLite web app that gives a college one proper place for lost and found items. Students post what they lost or found, the app points out reports that look like the same item, and an item only goes back once the person asking for it proves it's theirs.

![FindIt Campus lost and found portal on a laptop](https://project-api.codeaj.com/media/projects/images/findit-campus-smart-lost-found-portal-for-colleges-flask-final-year-pro_Wo5aQvE.webp)

**Get the full source code:** [FindIt Campus on CodeAj Marketplace](https://projects.codeaj.com/projects/findit-campus-smart-lost-found-portal-for-colleges-flask-final-year-project/)

**Watch the demo:** [FindIt Campus on YouTube](https://www.youtube.com/watch?v=3VWIb8wzkCw)

> This repository is a project overview. The source code is not stored here. It's available from the listing linked above.

## Why build a lost and found portal?

Most campuses still run lost and found through a notice board or a class WhatsApp group. A post about a missing ID card is gone from view within an hour, and anyone can say "that's mine". FindIt Campus turns this into a short, trackable process: report, match, claim, check, return.

## Features

- **Report lost or found items:** title, description, category, campus location, date and an optional photo.
- **Suggested matches:** the app compares every lost report with every open found report and gives each pair a score out of 100. Strong pairs show up on the item page, along with the reasons for the score.
- **A score you can explain:** the points come from text similarity, category, location and how close the dates are. There's no hidden model, so every number can be traced back to a simple rule.
- **Search and filters:** look through all items by keyword, lost or found, category and location.
- **Claims with proof:** to claim an item, a student has to describe something only the owner would know, like a sticker, a scratch or a lock screen photo.
- **Approve or reject:** the finder or an admin decides. Approving one claim closes the other pending claims on that item.
- **Private contact details:** phone and email are shown only after a claim is approved.
- **Return tracking:** once the item is handed over it's marked as returned and leaves the open list.
- **Student dashboard:** your reports, your claims and the claims waiting for your answer, on one page.
- **Admin panel:** totals, open and returned items, return rate, items by category, busiest locations and pending claims.
- **Secure login:** hashed passwords, session login and protected pages.
- **Demo data:** a seed script fills the app with sample users, items and claims so it looks real on the first run.

## How it works

```
Browser (HTML + CSS, Jinja2 templates)
        |
        v
Flask routes: auth, items, claims, dashboard, admin
        |
        +--> Matching module (difflib text similarity + category, place, date points)
        |
        v
SQLite database: users, items, claims
```

A report goes into SQLite. Each time an item page opens, the matching module scores it against open reports of the opposite type and lists the best ones. Claims move from pending to approved or rejected, and approved items move on to returned.

![FindIt Campus project overview](https://project-api.codeaj.com/media/projects/slider_images/findit-campus-smart-lost-found-portal-for-colleges-flask-final-y_WwRPjQb.webp)

![FindIt Campus page screenshot](https://project-api.codeaj.com/media/projects/slider_images/findit-campus-smart-lost-found-portal-for-colleges-flask-final-y_lHWeijr.webp)

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | Python 3, Flask 3 |
| Database | SQLite through Python's built-in sqlite3 module, no ORM |
| Templates | Jinja2 |
| Security | Werkzeug password hashing, session login |
| Matching | Python difflib plus simple scoring rules |
| Frontend | HTML5, CSS3, Inter font, inline SVG icons |

It needs no API keys and no database server, so it runs offline on Windows, macOS or Linux.

## Who is it for?

- BCA, MCA, BTech CSE and BSc IT students looking for a web development final year or mini project
- Students learning Flask who want one small codebase that covers routing, forms, file uploads, login, a relational database and admin roles
- Anyone who wants a starting point for a lost property system in a hostel, school, office or event

Basic Python and HTML are enough to follow the code.

## Get the full source code

The complete project is available on CodeAj Marketplace:

**[FindIt Campus: Smart Lost and Found Portal for Colleges](https://projects.codeaj.com/projects/findit-campus-smart-lost-found-portal-for-colleges-flask-final-year-project/)**

The download has the Flask app, the database schema, the matching module, the templates and CSS, the seed script and a README with setup steps. If you'd like help installing it or understanding the code, a setup and code walkthrough is offered as a separate paid service on the same page.

## About CodeAj Marketplace

[CodeAj Marketplace](https://projects.codeaj.com/) is a Bangalore-based store for final year and major project source code in Python, Django, Flask, machine learning, Next.js and more. More Flask projects are listed under [Flask projects with source code](https://projects.codeaj.com/source-code/flask-projects/).
