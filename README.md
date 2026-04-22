# Stories That Stick Framework — Kindra Hall

A Claude Code Skills plugin implementing the storytelling framework from Kindra Hall's *Stories That Stick*. Six skills that help you find, build, analyze, and convert business stories for any audience.

## Skills

| Skill | Command | What it does |
|-------|---------|-------------|
| **Story Finder** | `/story-find` | Surfaces hidden stories from your life and business through structured questioning |
| **Story Analyzer** | `/story-analyze` | Diagnoses existing stories against the framework, scores them, and converts between types |
| **Value Story** | `/story-value` | Builds sales/marketing stories that sell the transformation, not the product |
| **Founder Story** | `/story-founder` | Builds origin stories for investor pitches, About pages, and differentiation |
| **Purpose Story** | `/story-purpose` | Builds leadership stories for all-hands, keynotes, and team alignment |
| **Customer Story** | `/story-customer` | Builds systems for capturing authentic customer testimonials and social proof |

## The Framework

Every story follows **Normal → Explosion → New Normal** and requires four components:

1. **Identifiable character** — a specific person, not a company or segment
2. **Authentic emotion** — what the character felt
3. **A significant moment** — specific in time and space
4. **Specific details** — resonant with the target audience

The four story types serve different audiences:

| Type | Character | Audience | Goal |
|------|-----------|----------|------|
| Value | Customer in pain | Prospects | Sell the transformation |
| Founder | Founder | Investors / customers / talent | Sell the person |
| Purpose | Leader | Team | Align around a message |
| Customer | Customer (in their own voice) | Prospects | Credibility through authenticity |

## Installation

### As a Claude Code Plugin

```bash
claude plugin add git@github.com:Wrenbjor/Stories-That-Stick-Framework-Kindra-Hall.git
```

### Manual Installation

Clone this repo into your Claude Code skills directory:

```bash
git clone git@github.com:Wrenbjor/Stories-That-Stick-Framework-Kindra-Hall.git ~/.claude/plugins/stories-that-stick
```

## Usage

Once installed, the skills activate automatically when you ask Claude for help with storytelling, pitches, About pages, keynotes, testimonials, or marketing copy. You can also invoke them directly:

```
/story-find          # "I don't have any stories — help me find one"
/story-value         # "Help me write sales copy for my product"
/story-founder       # "I need an investor pitch / About page"
/story-purpose       # "I have an all-hands tomorrow"
/story-customer      # "I need better testimonials"
/story-analyze       # "Is this story working? What's wrong with it?"
```

## Attribution

Framework and methodology from *Stories That Stick* by Kindra Hall. These skills encode the book's principles as interactive Claude Code tools — they are not a substitute for reading the book.

## License

MIT
