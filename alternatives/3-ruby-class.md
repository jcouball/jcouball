<!-- markdownlint-disable MD013 -->

# James Couball

```ruby
class JamesCouball
  def role         = "Project lead of the git gem"
  def downloads    = 219_000_000 # and counting, as of December 2026
  def weekly       = 825_000     # average for the 12 weeks to December 20, 2026
  def dependents   = 700         # and counting: other gems that need the git gem
  def available?   = true        # full-time or consulting

  def skills
    {
      design:    ["Ruby APIs", "breaking changes with an upgrade path"],
      testing:   ["RSpec", "coverage", "documentation that runs as tests"],
      delivery:  ["GitHub Actions", "automated releases"],
      agents:    ["Claude Code", "GitHub Copilot"],
      platforms: ["Linux", "macOS", "Windows", "MRI", "JRuby", "TruffleRuby"],
      languages: ["Ruby", "Bash/Zsh", "SQL", "HTML", "CSS"],
      have_used: ["JavaScript", "TypeScript", "Python", "PowerShell", "Go"] # often through coding agents
    }
  end

  def recent_work
    [
      "Replaced the core classes of the git gem in version 5",
      "Published the skills I write for coding agents",
      "Released a gem that runs YARD documentation examples as tests",
      "Released a VS Code extension that previews MkDocs snippets"
    ]
  end

  def previously = "Yahoo, May 2004 to August 2024"
  def off_hours  = ["family", "piano", "video games"]
end
```

## The same thing in English

I lead the [`git` gem](https://github.com/ruby-git/ruby-git), Ruby's interface to the git command line. It has over 219 million
downloads as of December 2026, and averaged over 825,000 a week in the 12 weeks to December 20.
More than 700 other gems depend on it. Since leaving
Yahoo in August 2024, I have released versions 3, 4, 5, and 6. I have also released
[agent-plugins](https://github.com/jcouball/agent-plugins) for Claude Code,
[yard_example_test](https://github.com/main-branch/yard_example_test) for testing documentation, and
[mkdocs-snippet-lens](https://github.com/main-branch/mkdocs-snippet-lens) in TypeScript. I use coding agents,
and tests, review, and CI decide what I merge.

I am open to full-time and consulting work. Reach me on
[LinkedIn](https://www.linkedin.com/in/james-couball-76aa268/).

## Tools I use

**Proficient:**
<img src="../images/ruby.png" alt="" height="16"> Ruby ·
<img src="../images/shell.svg" alt="" height="16"> Bash/Zsh ·
<img src="../images/github.png" alt="" height="16"> GitHub Actions ·
<img src="../images/claude.svg" alt="" height="16"> Claude Code ·
<img src="../images/copilot.svg" alt="" height="16"> GitHub Copilot ·
<img src="../images/sql.png" alt="" height="16"> SQL ·
<img src="../images/sheets.png" alt="" height="16"> Google Sheets ·
<img src="../images/html.png" alt="" height="16"> HTML ·
<img src="../images/css.png" alt="" height="16"> CSS

**Have used, often through coding agents:**
<img src="../images/javascript.png" alt="" height="16"> JavaScript ·
<img src="../images/typescript.svg" alt="" height="16"> TypeScript ·
<img src="../images/python.png" alt="" height="16"> Python ·
<img src="../images/powershell.svg" alt="" height="16"> PowerShell ·
<img src="../images/go.svg" alt="" height="16"> Go

## Work history

I worked for <img src="../images/yahoo.svg" alt="" height="16"> Yahoo from May 2004 to August 2024. As a Continuous
Delivery Architect and Program Manager, I defined enterprise transformation programs,
helped teams carry them out, and wrote code to combine data from many enterprise
systems to track them.

Before that, I was an owner and the CTO of Enable, Inc., a consulting company. Clients
outsourced a wide variety of medium-sized projects to us. Cotelligent, a national IT
consulting company, acquired Enable in 1998, and I stayed on as a project manager
until I joined Yahoo.

## Open source

I lead or own these projects:

| Repository | Description |
| ---------- | ----------- |
| **Git and subprocesses** | |
| [ruby-git/ruby-git](https://github.com/ruby-git/ruby-git) | The Ruby `git` gem. I am the project lead. |
| [main-branch/process_executer](https://github.com/main-branch/process_executer) | Runs commands from Ruby. Extends `Process.spawn` with a timeout that kills the command, which `Open3` lacks, and the ability to tee output to multiple destinations at once, such as the terminal, a log file, and your own code. |
| [main-branch/track_open_instances](https://github.com/main-branch/track_open_instances) | Finds objects that were never closed, with the call stack that created them |
| **Testing** | |
| [main-branch/yard_example_test](https://github.com/main-branch/yard_example_test) | Runs the `@example` code in YARD docs as tests, so the examples stay correct. Derived from yard-doctest. |
| [main-branch/simplecov-rspec](https://github.com/main-branch/simplecov-rspec) | Lists the lines, branches, and methods that RSpec did not cover |
| [main-branch/rspec-path_matchers](https://github.com/main-branch/rspec-path_matchers) | RSpec matchers for files and directory trees |
| **Versions and command lines** | |
| [main-branch/version_boss](https://github.com/main-branch/version_boss) | Parses, compares, and increments gem versions. Formerly `semverify`. |
| [main-branch/command_line_boss](https://github.com/main-branch/command_line_boss) | Defines and parses command-line options on top of OptionParser |
| **Google APIs** | |
| [main-branch/sheets_v4](https://github.com/main-branch/sheets_v4) | Unofficial helpers for the Google Sheets V4 API |
| [main-branch/drive_v3](https://github.com/main-branch/drive_v3) | Unofficial helpers for the Google Drive V3 API |
| [main-branch/discovery_v1](https://github.com/main-branch/discovery_v1) | Unofficial helpers for the Google Discovery V1 API |
| **Beyond Ruby** | |
| [jcouball/agent-plugins](https://github.com/jcouball/agent-plugins) | Claude Code plugins with skills for testing, writing, and GitHub work. A project can override any skill without forking it. |
| [main-branch/mkdocs-snippet-lens](https://github.com/main-branch/mkdocs-snippet-lens) | TypeScript. A VS Code extension that previews MkDocs snippets. |

I have also contributed to these projects:

| Project | Description |
| ------- | ----------- |
| [jira-ruby](https://github.com/sumoheavy/jira-ruby/issues?q=author%3Ajcouball) | A Ruby client for the Jira REST API |
| [JRuby](https://github.com/jruby/jruby/issues?q=author%3Ajcouball) | Ruby on the Java Virtual Machine. Bug reports on processes and Windows. |
| [mkdocs-material](https://github.com/squidfunk/mkdocs-material/issues?q=author%3Ajcouball) | A Material Design theme for MkDocs |
| [RuboCop](https://github.com/rubocop/rubocop/issues?q=author%3Ajcouball) | A Ruby style checker and formatter |
| [Ruby](https://bugs.ruby-lang.org/issues/19403) | The reference implementation of Ruby, also called MRI |
| [TruffleRuby](https://github.com/truffleruby/truffleruby/issues?q=author%3Ajcouball) | Ruby on GraalVM |
| [YARD](https://github.com/lsegal/yard/issues?q=author%3Ajcouball) | A documentation tool for Ruby |
| [yard-lint](https://github.com/mensfeld/yard-lint/issues?q=author%3Ajcouball) | A linter for YARD documentation |

## Latest posts

* 2025-04-16: [Continuous Delivery for Ruby gems](../_posts/2025-04-16-continuous-delivery-for-ruby-gems.md)
* 2024-03-11: [Testing Ruby code that calls `abort` and `exit`](../_posts/2024-03-11-testing-ruby-exit-abort.adoc)
* 2022-03-21: [Defining Class Variables and Constants in Anonymous Classes](../_posts/2022-03-21-defining-class-variables-and-constants-in-an-anonymous-class.md)

## Fun facts

I love to spend time with family, play piano, and play video games.
