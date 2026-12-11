# Blog AI

A modern blog application built with Django that allows users to create, edit, and manage their blog posts, with an AI-oriented roadmap.

## Features

- User authentication (login/signup)
- Create, read, update, and delete blog posts
- Rich text editor for post content
- Responsive design using Bootstrap 5
- User-specific post management
- Clean and modern UI

## Tech stack

- Python 3.8+ · Django 4.2+
- Bootstrap 5 · Font Awesome 5

## Getting started

```bash
git clone https://github.com/thesooge/blog-ai.git
cd blog-ai
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Visit http://127.0.0.1:8000/ to see the blog in action.

## Usage

1. Register a new account or log in
2. Create new posts using the "New Post" button
3. Edit or delete your own posts using the buttons on each post
4. View all posts on the home page
5. Click on a post to view its full content

## Project structure

```
blog-ai/
├── blog/          # Main blog application (models, views, urls, templates)
├── static/        # Static files (CSS, JS)
├── templates/     # Base templates
├── manage.py
└── requirements.txt
```

## Author

Mohammadreza Baheriosgouei — AI & Data Science student at JMU Würzburg, backend developer.
