Angular allows you to generate an app shell by adding a new entry point to your project.

# 1. Switch Branch

Please run the following commands on your command line, e.g. in the root `basta-spring-2019-pwa-workshop` root folder:

```
$ git reset --hard
$ git clean -df
$ git checkout workshop/lab8
```

# 2. Re-install Packages

In order to support server-side rendering, we’ve added another dependency which you have to install. In order to do so, run:

```
$ npm install
```

# 3. Check index.html

Before we add server-side rendering to our project, let’s first check the existing build output. Please run:

```
$ npx ng build
```

In `dist/index.html`, you should see the following content of `app-root`: 

```html
<app-root>
    <div class="tt__spinner active">
    </div>
</app-root>
```

# 4. Prepare App Shell

Next, we’d like to generate the app shell. Fortunately, the Angular CLI has a schematic for this task. Please run on your console:

```
$ npx ng g appShell --client-project=sample-app --universal-project=server-app
```

# 5. Adjustments

The structure of our demo project is slightly different compared to a standard Angular CLI app. Hence, you’ll have to perform some minor changes in the generated `AppServerModule` (`src/app/app.server.module.ts`):

Change lines 4 and 5 to:

```ts
import { AppModule } from '../modules/app/app.module';
import { RootComponent } from '../modules/app/components/root/root.component';
```

And line 17 to:

```ts
  bootstrap: [RootComponent],
```

# 6. Generate App Shell

Now let’s run the App Shell generation by executing the following command:

```
$ npx ng run sample-app:app-shell
```

# 7. Inspect updated index.html

Now inspect the new file contents in `dist/index.html`. The `app-root` node now should look like the following:

```html
<app-root ng-version="7.0.0"><div class="tt"><app-menu><div class="tt__navigation"><button class="tt__hamburger" role="none" tabindex="-1"><span class="line"></span><span class="line"></span><span class="line"></span></button><nav id="navigation" class=""><ul><li routerlinkactive="active" tabindex="0" ng-reflect-router-link="/home" ng-reflect-router-link-active="active"><i class="material-icons">home</i><a>Home</a></li><li routerlinkactive="active" tabindex="0" ng-reflect-router-link="/info/features" ng-reflect-router-link-active="active"><i class="material-icons">check_circle</i><a>Features</a></li><li routerlinkactive="active" tabindex="0" ng-reflect-router-link="/info/debug" ng-reflect-router-link-active="active"><i class="material-icons">bug_report</i><a>Debug</a></li><li routerlinkactive="active" tabindex="0" ng-reflect-router-link="/info/about" ng-reflect-router-link-active="active"><i class="material-icons">perm_contact_calendar</i><a>About</a></li><!--bindings={}--></ul></nav></div></app-menu><div class="tt__blur-container"><app-header><div class="tt__app-bar"><h1>  </h1><!--bindings={}--><!--bindings={
  "ng-reflect-ng-if": "true"
}--><div class="indicator"><i class="material-icons">portable_wifi_off</i></div></div></app-header><app-notification><div class="tt__notification"><div class="message"><strong></strong><br>  </div><!--bindings={}--></div></app-notification><app-notification-settings><!--bindings={}--></app-notification-settings><router-outlet></router-outlet><app-shell _nghost-sc0=""><p _ngcontent-sc0=""> app-shell works!
</p></app-shell></div></div></app-root>
```

You can now see that the contents of the `app-root` have been rendered to the `index.html`. This way, the browser can display contents before JavaScript is evaluated.