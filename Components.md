# Components

* Components should be *self-contained* and *reusable*
* Custom components (e.g. custom widgets) should resemble built-in ones as much as possible, they should support properties, change events etc.
* Those features should not be emulated but *inherited* from the framework

The obvious way to implement components with ES6+ are *classes*. In fact, all major frameworks are going to build on ES6/ES7 classes:

### React

Instead of using the `React.createClass` method, components are defined as classes that extend `React.Component`:
```es6
class HelloWorld extends React.Component {
    render() {
        return <h1>Hello from {this.props.phrase}!</h1>;
    }
}
```
- http://egorsmirnov.me/2015/05/22/react-and-es6-part1.html
- https://babeljs.io/blog/2015/06/07/react-on-es6-plus

### Ember

They also have want to replace `Ember.Object.Extend({...` with something like:
```es6
class User extends Ember.Object {
  @computed firstName, lastName
  name() {
    return this.firstName + ' '  + this.lastName;
  }
}
```
They're waiting for es2016 decorators (aka annotations).

- https://github.com/rwjblue/ember-cli-esnext/issues/7#issuecomment-55472374
- https://github.com/emberjs/ember.js/issues/10341

### Angular2

The recommended way to write Angular2 apps is using TypeScript, which is a superset of ES6/ES7. Components are annotated classes as well.
```es6
@Component({
  selector: 'my-app',
  template: '<h1>My First Angular 2 App</h1>'
})
export class AppComponent {
  // ...
}
```

### Tabris

With 1.7, it will be possible to extend widgets like this:

```es6
class CommentItem extends Composite {
  constructor(properties) {
    // initialize properties
    super(properties);
    this.set({class: 'commentItem'});

    // add content
    this.append(
      new ImageView({class: 'avatar'}),
      new TextView({class: 'commentText'})
    );

    // react on property changes
    this.on('change:author', (target, author) => {
      this.apply({'.avatar': {
        image: author.avatarUrl
      }});
    });
    // ...
  }
}
```

Still a lot of code. Possible improvements:

- Merging default properties with constructor properties (Object.assign)
- Appending inner widgets based on a template (ES6 backtick literals)
- Easy way of binding properties to sub-widgets
- Since our API is influenced by Backbone.js, one of the options laid out in this post might apply to Tabris.js as well: http://benmccormick.org/2015/07/06/backbone-and-es6-classes-revisited/
