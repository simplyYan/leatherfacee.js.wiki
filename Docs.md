![Leahterfacee.js](https://raw.githubusercontent.com/simplyYan/leatherfacee.js/main/repo%20config/leatherfacee%20headerlogo.gif)

# Leatherfacee.js Documentation

Welcome to the official documentation for Leatherfacee.js, a lightweight JavaScript framework designed to provide a robust, modular, and easy-to-use structure for building front-end applications. This guide will help you understand the core features and how to use them effectively.

## Table of Contents
1. [ChainsawAnim Class](#chainsawanim-class)
2. [LefaceRender Class](#leface-render-class)
3. [Component System](#component-system)
4. [Concurrent Mode](#concurrent-mode)
5. [Static Site Generator](#static-site-generator)
6. [Directives](#directives)
7. [Router](#router)
8. [Observer](#observer)
9. [Services and Factories](#services-and-factories)

---

## ChainsawAnim Class

The `ChainsawAnim` class provides methods to create and manage CSS animations on DOM elements. 

### Methods

- **constructor(t)**: Initialize with a target element.
- **transform(t)**: Add a transformation to the list.
- **translate(x, y=0)**: Translate the element by `x` pixels horizontally and `y` pixels vertically.
- **rotate(deg)**: Rotate the element by `deg` degrees.
- **scale(x, y=x)**: Scale the element by `x` and `y` factors.
- **set(prop, value)**: Set a CSS property on the element.
- **duration(time)**: Set the duration of the animation.
- **end(callback)**: Apply the transformations and optionally execute a callback after the animation ends.
- **Timeout(config)**: Execute functions sequentially with a specified interval.
- **ATimeout(config)**: Execute functions with specified intervals for each.

### Example

```javascript
const anim = new ChainsawAnim('#myElement');
anim.translate(100, 50).rotate(45).scale(1.5).duration('1s').end(() => {
    console.log('Animation completed');
});
```

---

## LefaceRender Class

The `LefaceRender` class is responsible for rendering templates and managing data reactivity.

### Methods

- **constructor(options)**: Initialize with data, methods, target element, and template.
- **observe(data)**: Make data properties reactive.
- **compileTemplate()**: Compile the template with data bindings.
- **render()**: Render the compiled template to the target element.
- **bindDirectives()**: Bind directives in the template.

### Example

```javascript
const renderer = new LefaceRender({
    data: { message: 'Hello, World!' },
    target: document.getElementById('app'),
    template: '<p>{{message}}</p>'
});
```

---

## Component System

Leatherfacee.js supports a component-based architecture with support for computed properties and concurrent rendering.

### LefaceComponent

Base class for all components.

### LefaceComputedComponent

Extends `LefaceComponent` to support computed properties.

### LefaceConcurrentComponent

Extends `LefaceComputedComponent` to support concurrent rendering.

### Example

```javascript
class MyComponent extends LefaceComponent {
    render() {
        this.element = document.createElement('div');
        this.element.innerText = this.props.text;
        document.body.appendChild(this.element);
    }
}

const leface = new Leface();
leface.register('MyComponent', MyComponent);
leface.create('MyComponent', { text: 'Hello, Leatherfacee!' });
```

---

## Concurrent Mode

Enables concurrent rendering of components.

### ConcurrentMode

- **enqueue(component)**: Enqueue a component for concurrent rendering.

### Example

```javascript
class MyConcurrentComponent extends LefaceConcurrentComponent {
    renderComponent(props) {
        const element = document.createElement('div');
        element.innerText = props.text;
        document.body.appendChild(element);
        return element;
    }
}

leface.register('MyConcurrentComponent', MyConcurrentComponent);
leface.create('MyConcurrentComponent', { text: 'Rendering concurrently!' });
```

---

## Static Site Generator

Generate a static site from registered components.

### StaticSiteGenerator

- **generate()**: Generate static HTML files for all registered components and package them into a ZIP file.

### Example

```javascript
leface.generateStaticSite();
```

---

## Directives

Custom directives to extend HTML with custom behavior.

### LefaceDirectives

- **register(name, hook)**: Register a new directive.
- **apply(element, props)**: Apply directives to an element.

### Example

```javascript
lefaceDirectives.register('my-directive', (element, value) => {
    element.innerText = value;
});
```

---

## Router

Simple client-side router for single-page applications.

### LefaceRouter

- **registerRoute(path, component)**: Register a route with a component.
- **navigateTo(path)**: Navigate to a registered route.

### Example

```javascript
const router = new LefaceRouter();
router.registerRoute('/home', MyComponent);
router.navigateTo('/home');
```

---

## Observer

Observe changes to component properties and re-render components.

### LefaceObserver

- **observe(instance)**: Observe properties of an instance.
- **setProp(obj, prop, value)**: Set a property value and notify observers.

### Example

```javascript
const observer = new LefaceObserver();
observer.observe(myComponentInstance);
observer.setProp(myComponentInstance.props, 'text', 'Updated text!');
```

---

## Services and Factories

Provide a way to manage dependencies and create instances of objects.

### LefaceService

- **register(name, service)**: Register a service.
- **get(name)**: Retrieve a registered service.

### LefaceFactory

- **register(name, factory)**: Register a factory function.
- **create(name, ...args)**: Create an instance using a factory function.

### Example

```javascript
lefaceService.register('myService', new MyService());
const myService = lefaceService.get('myService');

lefaceFactory.register('myFactory', (arg1, arg2) => new MyClass(arg1, arg2));
const myInstance = lefaceFactory.create('myFactory', 'arg1', 'arg2');
```