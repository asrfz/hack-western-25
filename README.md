# Hack Western 25

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Create a `.env` file in the root directory:
```bash
cp .env.example .env
```

3. Add your Presage API key to `.env`:
```
PRESAGE_API_KEY=your_api_key_here
```

## Usage

The Presage API key is loaded from the `.env` file. Make sure to never commit your `.env` file to git.

