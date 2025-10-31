# AgriGuard
[![Ask DeepWiki](https://devin.ai/assets/askdeepwiki.png)](https://deepwiki.com/syntax-error002/carePLANT.git)

AgriGuard is a practical farm assistant application designed for crop disease identification. Leveraging the power of AI, users can upload an image of a plant and receive an instant diagnosis, potential causes, and actionable treatment recommendations.

## Core Features

*   **AI-Powered Diagnosis:** Upload a photo of a plant for an AI-driven analysis to identify potential diseases.
*   **Disease Identification:** Get detailed information about the identified disease, including its common and Latin names.
*   **Health Assessment:** The AI determines if the plant is healthy and provides a concise diagnosis summary.
*   **Comprehensive Knowledge Base:** Browse a curated database of common plant diseases, complete with symptoms, causes, prevention methods, and treatment options (both organic and chemical).

## Technology Stack

*   **Framework:** [Next.js](https://nextjs.org/) (with App Router)
*   **AI Integration:** [Google AI Studio (Genkit)](https://ai.google.dev/genkit) with the Gemini 1.5 Flash model
*   **UI/Styling:** [Tailwind CSS](https://tailwindcss.com/) & [shadcn/ui](https://ui.shadcn.com/)
*   **Language:** [TypeScript](https://www.typescriptlang.org/)
*   **Hosting:** Configured for [Firebase App Hosting](https://firebase.google.com/docs/app-hosting) and [Netlify](https://www.netlify.com/)

## Getting Started

### Prerequisites

*   Node.js (v20 or later recommended)
*   npm

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/syntax-error002/careplant.git
    cd careplant
    ```
2.  Install the dependencies:
    ```bash
    npm install
    ```
3.  Set up your environment variables. Create a file named `.env.local` in the root of the project and add your Google AI API key:
    ```
    GOOGLE_API_KEY="Your_Google_AI_API_key"
    ```
    You can obtain a key from [Google AI Studio](https://ai.google.dev/).

### Running the Application

*   To start the web application development server:
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:9002`.

*   To run the Genkit AI flows in development mode:
    ```bash
    npm run genkit:dev
    ```
    This will start the Genkit developer UI, which allows you to test and debug AI flows interactively.

## Project Structure

```
/
├── src/
│   ├── ai/
│   │   ├── genkit.ts           # Genkit AI configuration with Google AI plugin
│   │   └── flows/
│   │       └── diagnose-plant-flow.ts # The core AI flow for plant diagnosis
│   ├── app/
│   │   ├── page.tsx            # Main diagnosis page
│   │   └── knowledge-base/     # Routes for the disease knowledge base
│   ├── components/
│   │   ├── main-layout.tsx     # Main application layout with sidebar
│   │   └── ui/                 # UI components from shadcn/ui
│   └── lib/
│       ├── data.ts             # Static data for the knowledge base
│       └── types.ts            # TypeScript type definitions
├── docs/
│   └── blueprint.md            # Initial application design and style guidelines
└── next.config.ts              # Next.js configuration
```

## How It Works: The AI Diagnosis Flow

The core functionality is powered by an AI flow defined in `src/ai/flows/diagnose-plant-flow.ts` using Genkit.

1.  **Input:** The flow accepts a `photoDataUri` (a Base64 encoded image of the plant) and a brief `description`.
2.  **Prompting:** A detailed prompt instructs the `gemini-1.5-flash` model to act as an expert botanist. It is asked to:
    *   Identify the plant from the image.
    *   Assess its health (healthy or diseased).
    *   Provide a concise diagnosis based on visual evidence and a provided list of known diseases from `src/lib/data.ts`.
3.  **Output:** The model returns a structured `JSON` object containing:
    *   **Identification:** Whether it's a plant, its common name, and its Latin name.
    *   **Diagnosis:** A boolean for health status and a short text-based assessment.

This structured approach ensures consistent and reliable information is presented to the user on the front end.
