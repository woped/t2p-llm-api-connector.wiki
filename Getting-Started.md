Description: This page explains how to set up the application for Developement purposes

**Content:**
* **Prerequisites:**
  * Install Python 3.8+

  * Install WSL (if on Windows) and Docker (optional)


* **Setup Instructions:**
    1. Clone the repository.

    2. Install the requirements:
       ```bash
          pip install -r requirements.txt
          ```

    3. Configure the service: Set up your configuration in the config.py file or 
       environment variables. Configure the LLM service endpoints and API keys as needed.

    4. Run the application:
       ```bash
          python app.py
          ```
       or alternatively:
         ```bash
          flask run
          ```


* **Docker Setup (Optional):**
  * To build the docker image, navigate to the root directory of the project and run the following command:
      ```bash
         docker build -t llm-api-connector .
    
  * To run the application in docker, run the following command:
    ```bash
          docker run -p 5000:5000 llm-api-connector

  * The application will be accessible at http://localhost:5000/.

