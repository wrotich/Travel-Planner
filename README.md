# Travel Planner

An interactive command-line application that generates personalized 5-day travel itineraries using AI. Built with Jaseci and the Gemini AI model.

## Features

- 🌍 Generates detailed 5-day itineraries for any city
- 🎯 Customizable preferences:
  - Budget level (budget/mid-range/luxury)
  - Travel pace (relaxed/moderate/packed)
  - Interests (culture, food, adventure, nature, nightlife, shopping, history, art)
- 📋 Itinerary includes:
  - Day-by-day activities (morning, afternoon, evening)
  - Popular attractions and hidden gems
  - Local food recommendations
  - Practical transportation tips
  - Approximate costs in USD
  - Cultural etiquette tips

## Requirements

- Jaseci environment
- Access to Gemini AI model
- Python 3.12+
- Gemini API key

## Setup

1. Export your Gemini API key as an environment variable:
   ```bash
   export GEMINI_API_KEY="your-gemini-api-key"
   ```

## Usage

1. Ensure you have Jaseci installed and configured
2. Run the program:
   ```bash
   jac run travel_planner.jac
   ```
3. Follow the interactive prompts:
   - Enter a city name
   - Choose your budget level (1-3)
   - Select your preferred travel pace (1-3)
   - Specify your interests (comma-separated)

4. Get your personalized itinerary!

## Example Output

Here's a sample interaction and generated itinerary:

```
======================================================================
✈️  PERSONALIZED 5-DAY TRAVEL ITINERARY PLANNER  ✈️
======================================================================
Get a customized 5-day itinerary tailored to YOUR preferences!
Type 'exit' at any time to quit.

🌍 Enter a city name (or 'exit' to quit): Paris

📋 Let's customize your itinerary!

Budget level:
  1. Budget (backpacker-friendly)
  2. Mid-range (comfortable travel)
  3. Luxury (premium experiences)
Choose (1-3): 2

Travel pace:
  1. Relaxed (2-3 activities per day)
  2. Moderate (4-5 activities per day)
  3. Packed (6+ activities per day)
Choose (1-3): 2

Your interests (separate multiple with commas):
  Options: culture, food, adventure, nature, nightlife, shopping, history, art
Enter interests: culture, food, adventure, nature, nightlife, shopping, history, art

🔄 Generating your personalized itinerary for Paris...
   Budget: mid-range | Pace: moderate | Interests: culture, food, adventure, nature, nightlife, shopping, history, art

======================================================================
**Paris: A 5-Day Mid-Range Adventure (Culture, Food, Art & More)**

[Detailed itinerary includes:]
- Day-by-day breakdown of activities
- Morning, afternoon, and evening suggestions
- Local food recommendations
- Cultural sites and experiences
- Shopping opportunities
- Nightlife options
- Budget-friendly tips
- Transportation advice

[Sample from Day 1:]
Morning: Eiffel Tower visit
Afternoon: Champs-Élysées and Arc de Triomphe
Evening: Traditional brasserie dinner and Seine River cruise

[And continues with detailed plans for all 5 days...]
```

The generated itinerary is comprehensive and includes practical tips, costs, and cultural advice tailored to your preferences.

## Contributing

Feel free to submit issues and enhancement requests!
