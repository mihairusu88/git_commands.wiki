Angular requires Node.js.

* To check your version, run node -v in a terminal/console window.
* To get Node.js, go to [nodejs.org](https://nodejs.org/).

### Step 1: Install the Angular CLI
***
<code>npm install -g @angular/cli</code>

### Step 2: Create a workspace and initial application
***
<code>ng new my-app</code>

### Step 3: Serve the application
***
<code>cd my-app <br>ng serve --open</code> or <br>
<code>ng s -o</code>

### Create new components with Angular CLI
*** 
<code>ng generate component cards</code> or <br>
<code>ng g c cards</code><br>

This will create a folder "cards"(/app/cards) with all files needed inside your app root folder, and import automaticaly into app.module.ts located into /app folder.
