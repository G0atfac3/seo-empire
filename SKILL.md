# SEO Empire

AI-powered SEO content generation system. Researches keywords, analyzes competitors, and generates SEO-optimized articles at scale.

## What It Does

- Keyword research and clustering
- Competitor content analysis
- SEO-optimized article generation
- Internal linking suggestions
- Content scheduling and publishing

## Setup

### Prerequisites

1. **OpenAI API Key** - For content generation
2. **SerpAPI Key** (optional) - For Google search data
3. **WordPress API** (optional) - For auto-publishing

### Environment Variables

```bash
export OPENAI_API_KEY="your_openai_key"
export SERPAPI_KEY="your_serpapi_key"  # optional
```

### Installation

```bash
pip install requests openai beautifulsoup4
```

## Usage

### Generate keyword research

```bash
python seo-empire.py --keywords "AI tools" --output keywords.json
```

### Create optimized article

```bash
python seo-empire.py --article "best-ai-tools-2024" --keyword "AI tools" --words 2000
```

### Full content pipeline

```bash
python seo-empire.py --niche technology --articles 50
```

## Configuration

Edit `config/seo_config.json`:
- Target word count
- Keyword density
- SEO scoring threshold
- Internal linking rules

## Features

- Keyword clustering by topic
- SEO score calculator (reads like Hemingway, keyword density, headings)
- Competitor analysis
- Article outlines generator
- Meta description generation
- Auto-publishing to WordPress (optional)

## Cost

- OpenAI: ~$0.05-0.20 per article
- SerpAPI: ~$0.005 per search (optional)
