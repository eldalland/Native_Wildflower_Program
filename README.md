# Native Wildflower Program

A terminal guide to 48 American wildflowers. Look up a species, or browse by region, sunlight, hardiness, and toxicity. Built with Python and styled with [Rich](https://github.com/Textualize/rich).

Each entry covers the scientific name, region, hardiness zone, toxicity, germination details, and growing conditions.

## Setup

You need Python 3.13+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/eldalland/Native_Wildflower_Program.git
cd Native_Wildflower_Program
uv run main.py
```

## Commands

| Type | To see |
| --- | --- |
| `New England Aster` | Details for one flower, by common or scientific name |
| `list all` | Every flower, grouped by region |
| `northeast`, `southeast`, `midwest`, `southwest` | Flowers from one region |
| `full sun`, `partial shade`, `full shade` | Flowers by sunlight |
| `drought-tolerant`, `frost-tolerant` | Flowers by hardiness |
| `edible`, `toxic` | Flowers by safety |
| `add wildflower`, `remove wildflower` | Prompts to edit the list for the current session |
| `help` | All commands |
| `quit` | Exit |
