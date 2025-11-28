# Primal World Beliefs & Values Explorer

A beautiful, interactive web app for exploring and comparing personality survey results based on Primal World Beliefs and Portrait Values Questionnaire data.

## Features

- 📊 Interactive personality profiles with radar charts
- 🔍 Compare worldviews and values across individuals
- 🎯 Identify defining traits and similarities
- 👥 Group analysis and pairwise comparisons
- 🎨 Modern, responsive dark-themed UI

## Usage

1. Get your personality scores from [yourmorals.org](https://www.yourmorals.org)
2. Load your group's data in JSON format
3. Explore individual profiles and comparisons
4. Discover who sees the world like you do

## Deployment

This is a static single-page application that can be deployed to any static hosting service like Netlify, Vercel, or GitHub Pages.

## Data Format

```json
{
  "person_key": {
    "name": "Display Name",
    "worldview": {
      "good": 52,
      "alive": 13,
      ...
    },
    "values": {
      "stimulation": 99,
      "achievement": 61,
      ...
    }
  }
}
```

## Technologies

- Vanilla JavaScript
- Chart.js for radar visualizations
- Custom CSS with modern design patterns
