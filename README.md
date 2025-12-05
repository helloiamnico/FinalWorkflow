Amazon Brand Factory (Pro)
Dual-Engine AI Asset Generation System

📖 Project Overview
The Amazon Brand Factory is an autonomous, multi-agent AI pipeline designed to automate the creation of e-commerce listing assets. It acts as an on-demand creative agency, utilizing a Systems Analysis & Design approach to orchestrate logic, copywriting, and visual production simultaneously.

The system accepts a raw product concept (e.g., "Gold Watch") and specific technical constraints, returning a market-ready asset pack—including SEO-optimized copy and dual-angle professional imagery—in under 30 seconds.

⚡ Key Features
Dual-Engine Visualization: Utilizes parallel processing to generate two distinct image types simultaneously:

Hero Shot: White-background, 8k resolution studio photography.

Lifestyle Shot: Context-aware "in-use" imagery (e.g., detecting "Men's" vs "Women's" demographics).

Spec Compliance Protocol: AI agents are programmed to prioritize user-defined specifications (e.g., "24k Gold", "Sapphire Glass") over training data.

Real-World Product Recognition: Integrates knowledge retrieval to identify trademarks (e.g., Razer, Apple) and respect iconic design languages.

Hallucination Control: Backend sanitizers ensure valid JSON output, preventing "chatty" AI errors.

🛠️ Tech Stack
Frontend: HTML5, CSS3 (Amazon Dark Mode UI), JavaScript (Async/Await).

Orchestration: n8n (Self-Hosted via Docker).

Logic Engine: Ollama (Llama 3 Model) – Handling strategy and copywriting.

Visual Engine: OpenAI DALL-E 3 API – Handling image generation.

Infrastructure: Docker Desktop (Windows).

🏗️ System Architecture
The system utilizes a Multi-Agent Event-Driven Architecture:

Trigger (API Gateway): A local Webhook (/generate-art) captures the user's request payload.

Agent 1: Marketing Strategist (Llama 3): Analyzes the input to generate brand identity, SEO titles, and feature bullets. It decides whether to use internal knowledge (for real products) or creative invention (for generic concepts).

Parallel Processing Core (The "Diamond"): The workflow splits into two asynchronous branches to minimize latency:

Branch A (Studio): Generates prompt engineering for commercial product photography.

Branch B (Lifestyle): Generates prompt engineering for demographic and environmental context.

Synchronization (Merge Node): Await-logic ensures both visual assets are completed before proceeding.

Fulfillment (JavaScript Code Node): Performs data sanitization (Regex), aggregation (stitching text + images), and formatting.

Delivery: Returns a structured JSON object to the frontend for real-time rendering.

🚀 Installation & Setup
Prerequisites
Docker Desktop installed.

n8n installed (Self-hosted).

Ollama running locally (ollama serve).

Steps
Start Services: Ensure Docker containers for n8n and ollama are running.

Import Workflow: Import the provided .json workflow file into your n8n instance.

Configure Credentials:

Add your OpenAI API Key to the DALL-E nodes.

Ensure the HTTP Request node points to http://host.docker.internal:11434.

Launch Frontend: Open index.html in any modern web browser.

Activate: Click "Execute Workflow" in n8n (or toggle to Active) to start listening.

📝 Usage
Product Name: Enter a generic or real product name (e.g., "Gaming Headset").

Key Features (Optional): Enter strict constraints (e.g., "Pink, Cat Ears"). The AI will force these into the design.

Generate: Click "Create Asset Pack."

Result: View the generated Title, Bullet Points, Studio Image, and Lifestyle Image side-by-side.
