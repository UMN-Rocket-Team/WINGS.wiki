# Tech Stack

![wings-tech-stack](https://github.com/user-attachments/assets/566cf511-9635-413d-906a-313c7ddd4aba)

Wings is built on the [Tauri](https://v2.tauri.app/start/) Framework.

For those who are unfamiliar, a framework is essentially an existing set of libraries and files that help you accomplish a specific task (like building an app or setting up a server or website). Tauri is meant to simplify cross-platform app development by allowing us to display an HTML page as our front end.

Tauri is written in Rust and is one of the many reasons we use Rust on our backend.

Rust is a low-level language similar to the likes of C++. Its flagship feature is memory safety which ensures that code that is written will not make illegal accesses, etc so that we can be confident that our code is reliable and will run as expected.

Since we can do pretty much anything with HTML for the frontend, we choose to use another framework: [SolidJS](https://www.solidjs.com/guides/getting-started) to simplify frontend development.

SolidJS is a tool that helps you build websites more easily, especially when you want your page to change based on what’s happening in your code. It’s kind of like React (another popular tool).

Normally, if you want to show something like a number or a message on your webpage, and have it update when the value changes, you’d have to write extra JavaScript to find the right spot on the page and manually change it. That can get repetitive and messy.

SolidJS makes this easier by letting you mix your HTML and JavaScript together using something called JSX. You can create a special kind of variable called a signal, and when that signal changes, SolidJS automatically updates the page for you.

Example:
```{Jsx}
const count = createSignal(0);

function App() {
  return <p>The count is: {count()}</p>;
}
```

In this case, `count` is a signal. If you change its value somewhere in your code, SolidJS will automatically update the text on the page to match. You don’t have to write any extra code to make that happen.

Keep in mind that JSX and HTML might sometimes be used interchangeably–there are some differences–but for the most part the output section of a JSX file is just straight-up HTML. So if a comment says “This returns the graph display HTML” it's probably technically returning JSX, but syntactically there isn't much of a difference.

Another improvement we make is that we use Typescript instead of JavaScript. This is identical to JavaScript, except it is strongly typed. Strong Typing forces us to put types onto all of our variables and throws errors if types don't match (hopefully catching errors that you normally wouldn't notice in JavaScript)

Using TypeScript can be kind of confusing at times. All of our .js and .jsx files are relabeled as .ts and .tsx, but we still refer to them as JSX. Similarly, we still call it SolidJS, even though SolidTS would be a more accurate name.

<img alt="Screenshot of file names including .tsx and .ts extensions" src="https://github.com/user-attachments/assets/504150b2-c055-4b02-af86-ab7e9dabe764" />

Finally, instead of using a raw CSS document for stylization, we use a library called [Tailwind](https://tailwindcss.com/docs/styling-with-utility-classes). Tailwind is a popular CSS post-processor framework. CSS post-processing means taking a CSS shorthand like a class and replacing it with more complicated CSS. what this means for us is that we can stylize our front end almost exclusively by just assigning different classes from Tailwind’s website to our HTML elements. This allows for quicker and smoother development cycles.
<img alt="Screenshot of an HTML div with a class name containing Tailwind classes" src="https://github.com/user-attachments/assets/5182c080-c3b5-4548-a958-47fff4d6f802" />





