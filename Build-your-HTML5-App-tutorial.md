### Requirements

Porting your own HTML5 apps for Cozy Light is quite simple. Once your app is develop (we won't cover the how to develop a HTML app field, it's too wide), it requires too things to be deployable on Cozy Light:

* That your entry point is an `index.html` file located at the root of your file repository.
* That your app has a manifest named package.json describing it. 


### Manifest

Here is the manifest we used to port [CrappyBird](https://github.com/frankrousseau/CrappyBird) (an app I didn't develop) to Cozy Light:

```json
{
  "name": "crappy-bird",
  "displayName": "Crappy Bird",
  "description": "Flappy-bird html5 clone",
  "version": "1.0.0",
  "type": "static",
  "repository": {
    "type": "git",
    "url": "https://github.com/frankrousseau/CrappyBird.git"
  }
}
```

All fields are self-expliciit, let us know if you need more info about one of them.

### Recommended technologies

Here is a short list of cool and popular HTML5 technologies you could use to build your app:

* Frameworks: [Backbone](http://backbonejs.org/), [Angular](https://angularjs.org/), [React](http://facebook.github.io/react/)
* Storage: [PouchDB](http://pouchdb.com/)
* Game engines: [PixiJS](https://github.com/GoodBoyDigital/pixi.js), [Phaser](http://phaser.io/), [CreateJS](http://createjs.com/#!/CreateJS), [ThreeJS](http://threejs.org/)