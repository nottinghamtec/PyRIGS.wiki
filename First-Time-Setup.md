The steps to setup the new system are as follows
1. Clone the repo, cd into it
2. Create and activate a virtualenv per the instructions on the other page
3. `pipenv install`
4. Install NPM and Gulp
5. ```npm install && gulp build```
6. ```python manage.py migrate && python manage.py generateSampleData``` to populate the database

From then on you can run ```pipenv shell``` and then ```gulp watch``` to activate a live reloading development server. The livereload should also pickup on any JS/SCSS changes and automatically build them for you. 