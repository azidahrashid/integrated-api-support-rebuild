What you need to do when you clone the project

Clone the repo

git clone https://github.com/yourusername/yourproject.git
cd yourproject


Install Node dependencies
Tailwind, PostCSS, Autoprefixer are installed via npm. You only need to do this once per machine:

npm install


This reads package.json and installs everything in node_modules.

Rebuild Tailwind CSS
If you want to edit your CSS or HTML locally and see the Tailwind styles update:

npx tailwindcss -i ./src/input.css -o ./dist/tailwind.css --watch


Or, if you set the npm script:

npm run build:css

What you don’t need to do again

npm init → already done, package.json exists.

npm install -D tailwindcss postcss autoprefixer → already in package.json.

npx tailwindcss init -p → config files are already in the repo.

✅ Summary

When cloning on a new machine, you only need:

npm install → install dependencies

npm run build:css → generate Tailwind CSS

After that, you can start editing HTML/CSS and Tailwind will rebuild automatically.
