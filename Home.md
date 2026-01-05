# Developing with SpecKit, what I learned

## Rationale 

I decided to learn rust a while ago and needed an engaging project to do that as rust is not something I use at work.

I always wanted to rewrite my old arcanoid/breakout :bricks: style game [YaAC](https://github.com/cleder/yaac) :penguin: in a modern game framework.

I started by manually implemented the core foundations of the gameplay by hand, reading the documentation and following examples.
After I implemented the basic proof of concept - the basic mechanics of the gameplay -, it became clear that it would take a long time and a steep learning curve 

At the same time, I wanted to try out spec driven development with [GitHub :octocat: speckit](https://github.com/github/spec-kit).

## Searches:

Any websites or video recommendations would be probably outdated :sauropod: 🪦⏳🕰️ when you read this, instead search :duck: for:

- [Use SpecKit in an existing codebase](https://duckduckgo.com/?q=use+speckit+in+an+existing+codebase)
- [SpecKit Quick Start](https://duckduckgo.com/?q=SpecKit+Quick+Start)
- [SpecKit Tutorial](https://duckduckgo.com/?q=SpecKit+Tutorial)

### Links

- [How to write a great agents.md](https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/)
- [The Advent of Code.... Assistants](https://emma.has-a.blog/articles/advent-of-code-assistants.html) A concrete example and comparison between human and AI-generated code
- [How To Use Spec-Driven Development For Brownfield Code Exploration?](https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase) Spec Kit isn’t magic. It’s a serious engineering tool that rewards preparation, not blind trust. With the right setup: clear constitution, strong architecture, and task-level execution, it makes AI-assisted development measurable, predictable, and scalable. 

## Learnings:

Rust and spec driven development with AI agents is a good match because the restrictions of the language provide solid guard rails.

Rusts documentation and the second mover effect provide a solid foundation for LLM training, there is just not much horribly outdated legacy code to be trained on, and LLMS are probably trained on the [rustlings](https://rustlings.rust-lang.org/).

Choose the right model for Bevy, ask the model: "What is the latest version of Bevy?". If it answers "0.10", it is probably better to avoid it and look for a more up to date one, even with the constitution stating the latest pattern and antipatterns. "0.15" is Okay-ish at the time of writing 0.18 is a release candidate.

If you are running a markdown linter in your `pre-commit` exclude the speckit artifacts 

```
      exclude: '(^\.specify/templates/|^\.github/prompts/|specs).*'
```

Let it document itself, add the requirements for documentation to the constitution with clear guidelines. 
This may also serve well as a quasi integrated memory for agents. 

**Always** thoroughly **review** the created artifacts (1) `spec.md`, (2) `plan.md`, `research.md`, (3) `tasks.md` ... before moving on tho the next stage. The videos make this look as you could YOLO this, but this could not be further from the truth.

Do NOT let it introduce **feature creep**, when it asks you: "Do you also like me to implement 'some feature'?" answer with: "No stay on Mission, but this sounds like a good idea, create a follow-up issue to add to the roadmap."

At the end of a session, let the LLM reflect in a retrospective, and incorporate the findings in your constitution if applicable.
Prompts:

```
create a retrospective for this session and check if the developer guide should be amended
```

```
check the retrospective.md if all follow up items are addressed
```

```
create github issues for the Future work items 
```

You need some time to learn how to use `speckit` efficiently, it took me about a week to use it properly.
Use a fairly complex problem to learn the usage, simple TODO apps just won't cut it.

Embrace the issue tracker, this is where you flesh out future work and the foundation of what you feed into `/speckit.specify`

## TODO:
- add prompt how to incorporate the need for documentation in the constitution.
- add instructions to refactor the code that is likely to be touched in the implementation phase in a separate user story at the beginning of the implementation.
- add the need for a retrospective after the implementation phase to the constitution.
- add a detailed changelog, explaining the why and what of the changes.
-  ? https://github.com/bitovi/ai-enablement-prompts/blob/main/understanding-code/instruction-generation/README.md
- update PR template with instructions to generate retrospective and amend documentation with the findings.
- https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3
- https://gist.github.com/Web-Dev-Codi/29b25c56a0f1e2535d93614eab67b4d1
- https://github.com/thedotmack/claude-mem
- https://aibodh.com/posts/bevy-rust-game-development-chapter-4/