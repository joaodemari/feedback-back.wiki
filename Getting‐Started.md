# Getting Started

Follow these steps to get the project running locally.

## Prerequisites

- Java 21
- Maven

## Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/joaodemari/feedback-back.git
   cd feedback-back
   ```

2. **Build the project:**
   ```bash
   mvn clean install
   ```

3. **Run the application:**
   ```bash
   mvn spring-boot:run
   ```

The backend should now be running locally.

## Database

The project uses H2 as the default database (in-memory). You can configure other databases in the `application.properties` file.