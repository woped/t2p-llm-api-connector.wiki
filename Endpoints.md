**Description:** This page lists all available endpoints and their functionality.

**Content**:

- `/call_openai`:

  - **Method**: `POST`
  - **Description**: Calls the OpenAI GPT model to process text with configurable prompting strategies.
  - **Request Body**:
    ```json
    {
      "text": "Input text",
      "prompt_strategy": "Strategy name",
      "api_key": "Your OpenAI API key"
    }
    ```
  - **Response**: Returns the processed result from OpenAI GPT model.

- `/call_gemini`:

  - **Method**: `POST`
  - **Description**: Calls the Google Gemini model to process text with configurable prompting strategies.
  - **Request Body**:
    ```json
    {
      "text": "Input text",
      "prompt_strategy": "Strategy name",
      "api_key": "Your Gemini API key"
    }
    ```
  - **Response**: Returns the processed result from Google Gemini model.

- `/_/_/echo`:

  - **Method**: `GET`
  - **Description**: Health check endpoint to verify if the service is running.
  - **Response**: Returns `{ "success": true }` if the service is operational.

- `/metrics`:

  - **Method**: `GET`
  - **Description**: Exposes Prometheus metrics for monitoring service performance and usage.
  - **Response**: Returns metrics in Prometheus format including request counts, latency, and error rates.

