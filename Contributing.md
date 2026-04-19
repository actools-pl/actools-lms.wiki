# Contributing to ACTools LMS

## Development Environment

Prerequisites: Docker, Composer, Drush

```bash
git clone https://github.com/YOUR_USERNAME/actools-lms.git
cd actools-lms
docker-compose up -d
docker-compose exec php composer install
docker-compose exec php drush site:install
docker-compose exec php drush en lms_core lms_quiz lms_ai -y