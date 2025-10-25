# kss-e-vote-backend

[![Build Status](https://travis-ci.org/kiraboibrahim/kss-e-vote-backend.svg?branch=master)](https://travis-ci.org/kiraboibrahim/kss-e-vote-backend)
[![Built with](https://img.shields.io/badge/Built_with-Cookiecutter_Django_Rest-F7B633.svg)](https://github.com/agconti/cookiecutter-django-rest)

An E-Voting System. Check out the project's [documentation](http://kiraboibrahim.github.io/kss-e-vote-backend/).

# Prerequisites

- [Docker](https://docs.docker.com/docker-for-mac/install/)

# Initialize the project

Start the dev server for local development:

```bash
docker-compose up
```

Create a superuser to login to the admin:

```bash
docker-compose run --rm web ./manage.py createsuperuser
```
