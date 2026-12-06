# Web Development 

**Note**

- Switch to [Visual Studio Code](https://code.visualstudio.com/)

**Essential Dev Tools**

- [Vite+](https://viteplus.dev/guide)
- [pnpm](https://pnpm.io)
- [Oxlint](https://oxc.rs/docs/guide/usage/linter)
- [Oxfmt](https://oxc.rs/docs/guide/usage/formatter)
- [Vitest](https://vitest.dev/guide)
- [playwright](https://playwright.dev/)
- [Turborepo](https://turborepo.dev/docs)
- [tsdown](https://tsdown.dev/)
- [devcontainers](https://containers.dev/)
- [lefthook](https://github.com/evilmartians/lefthook)
- [varlock](https://varlock.dev/)

## Typescript

**Topics Covered**: 

- **Javascript**: objects, lists, lambda expressions, functions, generators
- **Typescript**: structural typing, generics, mapped types, conditional types
- **Async**: event loop, promises, async generators

- Get a gist of javascript syntax with [100+ JavaScript Concepts you Need to Know](https://www.youtube.com/watch?v=lkIFF4maKMU)
- If you have never written any Javascript read chapters 3 and 4 from [Programming Typescript](https://www.amazon.com/Programming-TypeScript-Making-JavaScript-Applications/dp/1492037656).
- [TypeScript Speedrun: Crash Course for Beginners](https://www.youtube.com/watch?v=YmxwicpROps)
- [Total Typescript](https://www.amazon.com/Total-Typescript-Matt-Pocock/dp/1718504160) covers typescript essentials well.
- Optionally, once you are comfortable with typescript, complete the course [Total Typescript](https://www.totaltypescript.com/)

Don't bother learning Javascript. You could pick it up by learning typescript from the above resources. When you need to dig deeper, use the following books.

- [Javascript The Definitive Gude](https://www.amazon.com/JavaScript-Definitive-Most-Used-Programming-Language/dp/1491952024)
- [JavaScript: The Good Parts: The Good Parts](https://www.amazon.com/JavaScript-Good-Parts-ebook/dp/B0026OR2ZY)

## Asynchronous Javascript

- [What the heck is the event loop anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ)
- [The Async Await Episode I Promised](https://www.youtube.com/watch?v=vn3tm0quoqE)
- Chapters 12, 13 from [Javascript - The Definitive Guide](https://www.amazon.com/dp/1491952024/)
- [The Hard Parts of Asynchronous JavaScript](https://master.dev/courses/javascript-new-hard-parts/)


## Node

- [Ryan Dahl: Node JS](https://www.youtube.com/watch?v=EeYvFl7li9E)
- [A Deep Dive into Node.js Streams | Masterclass](https://www.youtube.com/watch?v=edB964-YYpE)
- Getting Started, Asynchronous Work, Concurrency sections from [Learn Node.js](https://nodejs.org/learn)

## Unit Testing

- Learn section from [vitest guide](https://vitest.dev/guide/) starting with [vitest](https://vitest.dev/guide/learn/writing-tests)

## Effect

Effect is becoming almost as important to typescript as spring is to Java. So, please do not skip this.

- [Effect](https://effect.website/docs/v4/onboarding) is essential for constructing resilient applications using typescript either on client or on server.


### Workshops

Slightly older. Use corresponding github repositories provided. Use the older effect version(v3).

- [Effect TypeScript Library](https://www.youtube.com/watch?v=Lz2J1NBnHK4)
- [Production-grade app architecture with Effect](https://www.youtube.com/watch?v=upXJJ9maWPc)

### Docs

#### Getting Started

- [The Effect Type](https://effect.website/docs/v4/getting-started/the-effect-type)
- [Installation](https://effect.website/docs/v4/getting-started/installation)
- [Effect Language Service](https://github.com/Effect-TS/tsgo#lsp-based-linter)
- [Effect Dev Tools](https://marketplace.visualstudio.com/items?itemName=effectful-tech.effect-vscode)
- [Effect Playground](https://effect.website/play). Use it for simple effect snippets.

#### Required components

- [Creating Effects](https://effect.website/docs/v4/getting-started/creating-effects)
- [Effect Institute](https://www.effect.institute/) First two chapters are available.
- [Two Types of Errors](https://effect.website/docs/v4/error-management/two-error-types)
- [Schema](https://effect.website/docs/v4/schema/introduction)
- [Basic Concurrency](https://effect.website/docs/v4/concurrency/basic-concurrency)
- [Resource Management](https://effect.website/docs/v4/resource-management/introduction)

#### Optional components(highly recommended)

- [Observability](https://effect.website/docs/v4/observability/logging)
- [Streams](https://effect.website/docs/v4/stream/introduction)


## XState V6(currently beta)

- [Why state machines?](https://stately.ai/docs/xstate/v6/why-state-machines) 
- [Effective State Machines with XState - David Khourshid](https://www.youtube.com/watch?v=m-dSS55VO3Y)
- [Your first machine](https://stately.ai/docs/xstate/v6/your-first-machine)
- [Tutorial: build a media player](https://stately.ai/docs/xstate/v6/tutorial)
- [Announcing XState v6 beta](https://stately.ai/blog/2026-11-05-xstate-v6-beta).

Knowing basics is enough. Learn more from the official docs if you find this interesting and/or useful.

## Client Side Web

### HTML

Following course teaches semantic HTML and is careful not to break accessibility. Highly recommended.

- [HTML Essential Training](https://www.linkedin.com/learning/html-essential-training-22425519)

Alternatively, you could also use the following and cover the HTML section

- [Complete Intro to Web Development](https://master.dev/courses/web-development-v3/)

### CSS

Only CSS course you should need

- [Modern CSS Fundamentals](https://master.dev/courses/css-fundamentals/)

Alternatively you could also use the following

- [CSS for developers](css-for-js.dev)

Tailwind is very popular and used in majority of web applications. AI agents are very good at this.

- [Tailwind CSS 4+](https://master.dev/courses/tailwind-css-v2/)

### DOM

- Cover "Putting It All Together" section from [Complete Intro to Web Development](https://master.dev/courses/web-development-v3/)

### React

Start with the following tutorial, covers most of every day react concepts.

- [Tutorial: Tic-Tac-Toe](https://react.dev/learn/tutorial-tic-tac-toe)

I would highly recommend going through official docs on React. This is extremely well done, covers beginner to advanced topics.

- [ReactJS Learn](https://react.dev/learn)

You could follow up or skip the above and use the following course. This can take a long time, so skip what's not relevant to you(take advice from mentor).

- [Epic React](https://www.epicreact.dev/)

This course contains lot's of real world code, either follow along or pick a couple of these projects and implement them.

### Alternate UI frameworks/libraries

- [Effect UI](https://ui.effect.website/)
- [solid 2.0](https://docs.solidjs.com/)
- [astro](https://astro.build/)

## Server Size Web

- [Next.js](https://nextjs.org/learn/dashboard-app)
- Authentication with [Better auth(next.js)](https://www.youtube.com/watch?v=gzYTDGToYcw)
- Database access with [Drizzle](https://www.youtube.com/watch?v=vLze97zZKsU)

### Web APIs

- [Effect HttpApi](https://www.youtube.com/watch?v=xB3YKYwoqxM)
- [hono](https://www.youtube.com/watch?v=Wuo7OOaSgmI)

### Infrastructure as Code

- [alchemy](https://alchemy.run/getting-started/)
