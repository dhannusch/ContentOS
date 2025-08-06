# Content Operating System

A Claude Code-powered content research and ideation system that orchestrates multiple AI agents to discover trending topics, analyze viral content patterns, and generate strategic content ideas across multiple platforms.

## 🎯 What This System Does

The Content Operating System automates content research and ideation by:

- **Analyzing trending topics** across blogs, social media, and communities
- **Extracting viral content formulas** from high-performing creators
- **Identifying content gaps** and opportunities in your niche
- **Generating platform-specific content ideas** with engagement optimization
- **Providing actionable insights** for content strategy

## 🚀 Quick Start

### Prerequisites

- [Claude Code](https://docs.anthropic.com/claude/docs/claude-code) subscription (or Claude API access)
- MCP servers for enhanced functionality

### 1. Clone and Setup

```bash
git clone https://github.com/dhannusch/ContentOS.git
cd ContentOS
```

### 2. Configure Your Context

The `CONTEXT.md` file is crucial - it provides Claude Code with ongoing context about who you are, what you're working on, and what your goals are. This ensures all AI agents understand your business and create relevant content.

Edit `CONTEXT.md` to include your:

- Business information and positioning
- Target audience and industry focus
- Brand voice and content themes
- Current capabilities and goals

**Important**: Replace all placeholders in `[brackets]` with your specific information. Fill this out however you see fit - the more detailed and accurate it is, the better your content will be.

### 3. Customize Research Sources

Update the following files with sources relevant to your industry.

**Quick Tip**: Use Find (Cmd/Ctrl+F) to search for `<CUSTOMIZE:` across all files to locate all placeholders that need updating.

**Blog Sources** (`.claude/agents/blog-researcher.md`):

```markdown
# Blog Sources to Research

- https://your-industry-blog-1.com/
- https://your-industry-blog-2.com/
- https://your-industry-blog-3.com/
```

**Twitter Accounts** (`.claude/agents/twitter-x-researcher.md`):

```markdown
# Twitter/X Accounts to Research

- https://x.com/industry_expert_1
- https://x.com/industry_expert_2
- https://x.com/industry_expert_3
```

**YouTube Channels** (`.claude/agents/youtube-researcher.md`):

```markdown
# YouTube Channels to Research

- https://www.youtube.com/@industry_channel_1
- https://www.youtube.com/@industry_channel_2
- https://www.youtube.com/@industry_channel_3
```

### 4. Initialize the System

Once you've filled out all placeholders in `CONTEXT.md` and customized your research sources, run within Claude Code:

```
/init
```

This will create the `CLAUDE.md` file that provides Claude Code with your project context.

### 5. Install MCP Servers

The system works best with these MCP servers enabled. Most can be found on [smithery.ai](https://smithery.ai):

- [YouTube Toolbox](https://smithery.ai/server/@jikime/py-mcp-youtube-toolbox) - For YouTube video analysis
- [X/Twitter Server](https://smithery.ai/server/@NexusX-MCP/x-v2-server) - For Twitter analysis (Note: Twitter rate limits aggressively, so the twitter-x-researcher uses alternative methods)
- [Reddit MCP](https://smithery.ai/server/@ruradium/mcp-reddit) - For Reddit community analysis
- [Perplexity Search](https://smithery.ai/server/@arjunkmrm/perplexity-search) - For web research and SEO
- [Hacker News](https://smithery.ai/server/@imprvhub/mcp-claude-hackernews) - For tech community insights
- [Google Search](https://smithery.ai/server/@gradusnikov/google-search-mcp-server) - For general web research
- [Smart Web Crawler](https://github.com/dhannusch/smart-web-crawler-mcp) - Custom MCP for blog analysis (used by blog-researcher)

**Note**: Most of these servers require API keys to function. Setup instructions are available on their respective pages.

### 6. Start Using the System

Open Claude Code in your ContentOS directory and try:

```
/ideas
```

This will orchestrate all research agents and generate a comprehensive content ideas report.

## 🛠️ Available Commands

### `/ideas` - Content Ideas Generator

Orchestrates multiple research agents to discover trending topics and generate content ideas across YouTube, Twitter, and LinkedIn.

**What it does:**

- Analyzes trending topics across your specified sources
- Extracts successful content formulas and patterns
- Generates platform-specific content ideas
- Provides engagement optimization recommendations
- Creates a CSV file with actionable content ideas

### `/content-formulas-twitter` - Twitter Formula Analysis

Analyzes viral Twitter content to extract reusable engagement formulas.

**What it does:**

- Studies high-performing tweets from specified accounts
- Identifies structural patterns and emotional triggers
- Creates reusable content templates
- Provides engagement optimization strategies

## 🤖 AI Agents

The system includes specialized research agents:

### Blog Researcher

- Analyzes high-performing blog content
- Extracts content formulas and engagement patterns
- Identifies trending topics and content gaps

### Twitter/X Researcher

- Studies viral social media content
- Analyzes engagement patterns and hooks
- Extracts reusable content templates

### YouTube Researcher

- Analyzes high-performing video content
- Studies title, thumbnail, and hook effectiveness
- Identifies trending video formats and topics

### Perplexity Researcher

- Conducts comprehensive web research
- Analyzes keyword opportunities
- Provides competitive intelligence

### Reddit Researcher

- Monitors trending discussions in relevant subreddits
- Identifies pain points and content opportunities
- Analyzes community engagement patterns

### Hacker News Researcher

- Tracks trending tech discussions
- Identifies emerging technology trends
- Analyzes community sentiment

## 📊 Output Formats

The system generates several types of reports:

### Content Ideas Report (`content_ideas_[DATE].csv`)

```csv
platform,content_type,title,hook,description,estimated_effort,trending_score,alignment_score
YouTube_Video,Tutorial,"Example Title","Hook example","Description",High,9,10
```

### Research Reports (`research_results_[timestamp]/`)

- Blog findings with engagement metrics
- Twitter analysis with viral formulas
- YouTube insights with optimization tips
- Reddit discussions and opportunities
- SEO keyword research

### Content Formulas (`/formulas/`)

Reusable templates extracted from high-performing content across platforms.

## ⚙️ Customization

### Adding New Research Sources

The agent files contain `<CUSTOMIZE:` placeholders throughout. Use Find (Cmd/Ctrl+F) to search for `<CUSTOMIZE:` to locate all areas needing customization.

1. **For Blogs**: Add URLs to `blog-researcher.md`
2. **For Twitter**: Add accounts to `twitter-x-researcher.md`
3. **For YouTube**: Add channels to `youtube-researcher.md`
4. **For Reddit**: Update subreddit lists in agent configurations

### Modifying Agent Behavior

Each agent can be customized by editing their respective `.md` files in `.claude/agents/`:

- Adjust research focus areas
- Modify analysis frameworks
- Change output requirements
- Update tool configurations

### Creating Custom Commands

Add new slash commands by creating `.md` files in `.claude/commands/` following the existing patterns.

## 🔧 Troubleshooting

### Common Issues

**MCP Server Connection Issues:**

- Run `/mcp` in Claude Code to see your installed MCP servers
- Click through and authenticate each server for them to work properly
- Verify MCP servers are properly installed from smithery.ai or custom sources
- Check `.claude/settings.local.json` configuration
- Restart Claude Code after configuration changes
- Ensure API keys are properly configured for each server

**Research Agents Not Finding Content:**

- Verify source URLs are accessible
- Check if websites block automated access
- Update research sources with current, active accounts/sites

**Low Quality Content Ideas:**

- Ensure `CONTEXT.md` is thoroughly completed
- Verify research sources align with your industry
- Check that target accounts/sources are active and relevant

### Getting Help

1. Check the [Claude Code documentation](https://docs.anthropic.com/claude/docs/claude-code)
2. Verify your MCP server configurations
3. Ensure all placeholders in configuration files are replaced
4. Test individual agents before running full research cycles

## 🤝 Contributing

This is an open-source Content Operating System template. Feel free to:

- Fork and customize for your specific needs
- Submit improvements and bug fixes
- Share additional MCP server integrations
- Add new research agent types

## 📄 License

MIT License - feel free to use and modify for your needs.

## 🙏 Acknowledgments

- Built on [Claude Code](https://docs.anthropic.com/claude/docs/claude-code) by Anthropic
- Uses various MCP servers for enhanced functionality
- Inspired by systematic approaches to content creation

---

**Ready to transform your content strategy?** Start by customizing your `CONTEXT.md` file and running `/ideas` to see the system in action!
