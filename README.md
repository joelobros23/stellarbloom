# StellarBloom - UUL17WI

![StellarBloom Banner](https://via.placeholder.com/1200x400/2E8B57/FFFFFF?text=StellarBloom%20-%20Cultivate%20Your%20Knowledge)

**Project Identifier:** UUL17WI
**Version:** 1.0.0
**Status:** Actively Developed

## About StellarBloom

Welcome to **StellarBloom**, an innovative Ruby on Rails application designed to be a vibrant ecosystem for cultivating, sharing, and discovering "blooms" of knowledge. In an increasingly interconnected world, information often resides in silos or is presented in overwhelming quantities. StellarBloom aims to revolutionize this by providing a structured, engaging, and collaborative platform where users can craft intricate knowledge modules – ranging from concise tutorials and deep-dive analyses to personal project showcases and curated learning paths – and share them with a global community.

The unique identifier, **UUL17WI**, stands for the **Universal Undergraduate Learning Initiative, Cohort 17, Week 1, Iteration 1**. This project was conceived and developed as a foundational capstone project within this prestigious program, focusing on leveraging modern web technologies to address contemporary challenges in knowledge dissemination and collaborative learning. Our mission is to empower individuals to not only consume information but to actively participate in its creation and refinement, fostering a collective intelligence that truly blossoms.

StellarBloom isn't just another content platform; it's a dynamic garden where ideas cross-pollinate, insights are nurtured, and learning becomes an interactive, rewarding experience. Whether you're an educator looking to share complex concepts, a student building a portfolio of understanding, a professional documenting best practices, or simply a curious mind eager to explore, StellarBloom offers the tools and community to thrive.

## Key Features

StellarBloom is engineered with a comprehensive suite of features to ensure a robust, secure, and delightful user experience. Each component is meticulously crafted to support our core mission of knowledge cultivation and sharing.

### 1. **Intuitive Bloom Creation & Management**

*   **Rich Text Editor:** Empower users with a powerful, markdown-enabled rich text editor for creating visually appealing and structured "Blooms" (our term for knowledge modules). Supports images, code blocks, tables, and multimedia embeds.
*   **Bloom Versioning & Drafts:** Never lose progress. Users can save drafts, and every published update creates a new version, allowing for historical review and rollback.
*   **Categorization & Tagging:** Organize Blooms effectively using a flexible categorization system and dynamic tagging. This enhances discoverability and semantic grouping.
*   **Resource Embedding:** Seamlessly integrate external resources like YouTube videos, GitHub Gists, Google Drive documents, or academic papers directly into Bloom content.
*   **Collaborative Editing (Planned):** Future iterations will introduce real-time collaborative editing capabilities, allowing multiple users to contribute to a single Bloom simultaneously.

### 2. **Dynamic Discovery & Search**

*   **Advanced Search Engine:** A robust search functionality powered by PostgreSQL's full-text search (or potentially ElasticSearch in future iterations) allows users to find Blooms by keywords, categories, tags, authors, or content.
*   **Personalized Recommendations:** Leverage machine learning (basic algorithmic recommendations in v1, expanding to ML in v2) to suggest relevant Blooms based on user activity, interests, and interaction history.
*   **Curated Collections & Pathways:** Users can group related Blooms into "Collections" or "Learning Pathways," providing structured learning journeys or thematic groupings.
*   **Trending & Popular Blooms:** Showcase the most engaging and widely read content through dynamic trending algorithms.

### 3. **Engaging Community & Collaboration Tools**

*   **User Profiles & Portfolios:** Each user has a customizable profile showcasing their authored Blooms, contributions, activity feed, and interests.
*   **Comments & Discussions:** Foster lively discussions around Blooms with threaded comments, replies, and notifications.
*   **Ratings & Reviews:** Users can rate Blooms, providing valuable feedback and helping others discover high-quality content.
*   **Follow & Subscribe:** Follow favorite authors or subscribe to specific Bloom categories/tags to receive updates.
*   **Sharing Capabilities:** Easily share Blooms across various social media platforms or via direct links.
*   **Notifications System:** Real-time and email notifications for new comments, follows, recommendations, and important platform updates.

### 4. **Robust User Management & Security**

*   **Secure Authentication:** Implements industry-standard authentication (Devise gem) with password hashing (Bcrypt), session management, and secure password reset mechanisms.
*   **Role-Based Access Control (RBAC):** Differentiates between various user roles (e.g., Guest, Standard User, Verified Contributor, Moderator, Administrator) with granular permissions.
*   **Email Verification:** Ensures authenticity and security of user accounts upon registration.
*   **CSRF & XSS Protection:** Built-in Rails security features to guard against common web vulnerabilities.
*   **Content Moderation Tools:** Administrators and moderators have dedicated tools to review, approve, or flag content, ensuring a safe and respectful community environment.

### 5. **Performance & Scalability**

*   **Optimized Database Queries:** ActiveRecord queries are fine-tuned for efficiency, utilizing eager loading and indexing strategies.
*   **Caching Mechanisms:** Implements fragment caching, page caching (where appropriate), and object caching (e.g., Redis for frequently accessed data) to reduce database load and improve response times.
*   **Asynchronous Processing:** Leverages Sidekiq (or similar) for background jobs, offloading non-critical tasks like email notifications, image processing, and complex data analysis to improve user experience.
*   **Asset Pipeline Optimization:** Utilizes Rails' asset pipeline for efficient compilation, minification, and caching of CSS and JavaScript assets.

### 6. **Administrative & Analytics Dashboard**

*   **Comprehensive Admin Panel:** A dedicated dashboard for administrators to manage users, roles, categories, tags, content moderation queues, and platform settings.
*   **Basic Analytics Integration:** Tracks key metrics such as user growth, Bloom views, popular content, and engagement rates. (Integration with external analytics tools like Google Analytics or equivalent is straightforward).
*   **Error Logging & Monitoring:** Integrates with error tracking services (e.g., Sentry) and provides robust internal logging for system health monitoring.

## Technology Stack

StellarBloom is built on a modern and robust technology stack, primarily centered around Ruby on Rails, known for its convention-over-configuration philosophy, developer productivity, and strong community support.

*   **Backend:**
    *   **Ruby:** Version `3.2.2`
    *   **Rails:** Version `7.0.8` (Hotwire, Turbo, Stimulus for dynamic frontend interactions)
    *   **Database:** PostgreSQL (`~> 1.2`) - chosen for its robustness, advanced features (like full-text search), and scalability.
    *   **Background Jobs:** Sidekiq (`~> 7.1`) with Redis (`~> 5.0`) - for asynchronous processing and caching.
    *   **Authentication:** Devise (`~> 4.9`) - battle-tested flexible authentication solution.
    *   **Authorization:** Pundit (`~> 2.3`) - lightweight and powerful authorization.
    *   **Rich Text Editor:** Action Text (`~> 7.0`) - native Rails rich text editing solution with Trix editor.
    *   **Image Uploads:** Active Storage (`~> 7.0`) - for handling file uploads, integrated with cloud storage (e.g., AWS S3, Google Cloud Storage in production).
    *   **API Development:** Built-in Rails API capabilities (potential for a separate API-only backend in future for mobile apps).
*   **Frontend:**
    *   **HTML5, CSS3, JavaScript (ES6+)**
    *   **Framework:** Tailwind CSS (`~> 3.0`) - for rapid UI development and highly customizable designs.
    *   **JavaScript Framework:** Stimulus.js (`~> 3.2`) - for modest JavaScript needs and enhancing HTML with behavior.
    *   **Bundling:** esbuild (`~> 0.17`) - for fast JavaScript bundling.
    *   **Package Manager:** Yarn (`~> 1.22`) - for managing frontend dependencies.
*   **Testing:**
    *   **Unit/Integration:** RSpec (`~> 3.12`)
    *   **Feature/System:** Capybara (`~> 3.39`) with Selenium/Chromedriver
    *   **Mocks/Stubs:** Factory Bot Rails (`~> 6.2`), Faker (`~> 3.0`)
*   **Deployment:**
    *   **Version Control:** Git
    *   **Hosting:** Cloud-agnostic deployment strategy (Heroku, AWS EC2/ECS, DigitalOcean Droplets, Render)
    *   **CI/CD (Planned):** GitHub Actions or similar for automated testing and deployment.

## Project Structure Overview

The StellarBloom project adheres to the standard Ruby on Rails directory structure, with a few key additions for clarity and maintainability:

*   `app/`: Contains the core application code (models, views, controllers, helpers, assets, channels).
    *   `app/models/bloom.rb`: Defines the Bloom knowledge module.
    *   `app/views/blooms/`: HTML templates for Bloom-related actions.
    *   `app/controllers/blooms_controller.rb`: Handles Bloom-specific logic.
    *   `app/javascript/controllers/`: Stimulus controllers for frontend interactivity.
    *   `app/assets/stylesheets/application.tailwind.css`: Main Tailwind CSS file.
*   `config/`: Configuration files (database, routes, initializers, credentials).
*   `db/`: Database schema, migrations, and seeds.
*   `lib/`: Custom libraries or modules that don't fit into `app/`.
*   `public/`: Static assets.
*   `storage/`: Active Storage files.
*   `test/` or `spec/`: Test files (RSpec for this project).
*   `vendor/`: Third-party code.

## Installation

To get StellarBloom up and running on your local machine, please follow these detailed steps.

### Prerequisites

Before you begin, ensure you have the following software installed:

*   **Ruby:** Version `3.2.2` (or compatible with Rails 7.0.x). We recommend using `rvm` or `rbenv` for Ruby version management.
    ```bash
    # Check Ruby version
    ruby -v
    # If not installed or wrong version, use rbenv or rvm:
    # rbenv install 3.2.2
    # rbenv global 3.2.2
    ```
*   **Ruby on Rails:** Version `7.0.8`.
    ```bash
    gem install rails -v 7.0.8
    # Check Rails version
    rails -v
    ```
*   **Bundler:** A dependency manager for Ruby.
    ```bash
    gem install bundler
    ```
*   **PostgreSQL:** Version `9.5` or higher.
    *   **macOS:** `brew install postgresql`
    *   **Debian/Ubuntu:** `sudo apt-get install postgresql libpq-dev`
    *   **Windows:** Download the installer from [PostgreSQL website](https://www.postgresql.org/download/windows/).
*   **Node.js:** Version `16.x` or higher.
    *   **macOS (via Homebrew):** `brew install node`
    *   **Other OS:** Refer to [Node.js website](https://nodejs.org/en/download/)
*   **Yarn:** Version `1.22.x` or higher (used for managing frontend JavaScript dependencies).
    ```bash
    npm install --global yarn
    # Check Yarn version
    yarn -v
    ```
*   **Git:** For cloning the repository.
    ```bash
    # Check Git version
    git --version
    ```

### Step-by-Step Local Setup

1.  **Clone the Repository:**
    Start by cloning the StellarBloom repository to your local machine:
    ```bash
    git clone https://github.com/your-username/stellarbloom-uul17wi.git
    cd stellarbloom-uul17wi
    ```
    (Replace `your-username` with the actual GitHub organization or user where the project resides.)

2.  **Install Ruby Gems:**
    Install all the required Ruby gems specified in the `Gemfile`:
    ```bash
    bundle install
    ```

3.  **Install JavaScript Dependencies:**
    Install all the required Node.js packages specified in `package.json`:
    ```bash
    yarn install
    ```

4.  **Database Setup:**
    StellarBloom uses PostgreSQL. You'll need to create the database, run migrations, and seed it with initial data.

    *   **Create Database Configuration:**
        Copy the example database configuration file:
        ```bash
        cp config/database.yml.example config/database.yml
        ```
        Then, edit `config/database.yml` to reflect your local PostgreSQL credentials (username, password if any). By default, Rails expects your local PostgreSQL user to be your system username.

    *   **Create Databases:**
        ```bash
        rails db:create
        ```

    *   **Run Migrations:**
        Apply all the database schema changes:
        ```bash
        rails db:migrate
        ```

    *   **Seed the Database (Optional but Recommended):**
        Populate your database with some initial data (e.g., categories, a default admin user, example blooms) for development:
        ```bash
        rails db:seed
        ```
        *Note: The `db:seed` command typically creates an admin user. Check `db/seeds.rb` for default credentials or instructions.*

5.  **Environment Variables:**
    Some sensitive configurations are managed via environment variables or encrypted Rails credentials.

    *   **Credentials:** Rails 7 uses `credentials.yml.enc` for sensitive data like API keys. To edit them:
        ```bash
        EDITOR="nano" rails credentials:edit
        ```
        (Replace `nano` with your preferred text editor, e.g., `code --wait`, `vim`). You'll need the `RAILS_MASTER_KEY` to open and edit this file. The `config/master.key` file should be present in your local environment, *but never committed to version control in production deployments*. For local development, this key is usually generated on `rails new`.

    *   **Local `.env` File (Optional for some settings):**
        If the project uses the `dotenv-rails` gem for non-sensitive local environment variables, copy the example:
        ```bash
        cp .env.example .env
        ```
        Then, customize `.env` as needed. (e.g., `MAILER_ADDRESS`, `REDIS_URL`, etc.).

6.  **Start the Rails Server:**
    Once everything is set up, you can start the development server:
    ```bash
    rails s
    ```
    The application should now be accessible in your web browser at `http://localhost:3000`.

7.  **Run Tests:**
    It's good practice to ensure everything is working as expected by running the test suite:
    ```bash
    bundle exec rspec
    ```

### Common Issues & Troubleshooting

*   **Database connection errors:** Double-check your `config/database.yml` credentials and ensure your PostgreSQL server is running (`pg_ctl -D /usr/local/var/postgres start` on macOS).
*   **Missing JavaScript dependencies:** Ensure `yarn install` completed without errors.
*   **Ruby version conflicts:** Use `rbenv` or `rvm` to manage and switch to the specified Ruby version.
*   **`RAILS_MASTER_KEY` error:** Make sure `config/master.key` is present and contains the correct key.

## Contributing

StellarBloom thrives on community contributions! We welcome and encourage developers of all skill levels to help us improve, expand, and refine this platform. Whether you're fixing a bug, adding a new feature, improving documentation, or proposing an enhancement, your efforts are highly valued.

### Code of Conduct

To ensure a welcoming and inclusive environment for everyone, StellarBloom adheres to the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/0/code_of_conduct.html). Please read and understand it before contributing. All interactions should be respectful and professional.

### How to Contribute

1.  **Fork the Repository:**
    Start by forking the `stellarbloom-uul17wi` repository on GitHub. This creates a personal copy of the project under your account.

2.  **Clone Your Fork:**
    Clone your forked repository to your local machine:
    ```bash
    git clone https://github.com/your-github-username/stellarbloom-uul17wi.git
    cd stellarbloom-uul17wi
    ```
    Replace `your-github-username` with your actual GitHub username.

3.  **Set Upstream Remote:**
    Add the original StellarBloom repository as an "upstream" remote. This allows you to fetch changes from the main project:
    ```bash
    git remote add upstream https://github.com/original-repo-owner/stellarbloom-uul17wi.git
    git fetch upstream
    ```
    (Replace `original-repo-owner` with the actual owner, e.g., `stellarbloom-org` or similar).

4.  **Create a New Branch:**
    Before making any changes, create a new branch for your feature, bug fix, or enhancement. Use a descriptive name:
    ```bash
    git checkout -b feature/your-feature-name
    # or
    git checkout -b bugfix/issue-description
    ```

5.  **Make Your Changes:**
    Implement your feature, fix the bug, or update the documentation. Ensure your code adheres to the existing coding style and conventions.

    *   **Run Tests:** If you're adding new features or fixing bugs, make sure to write corresponding tests (RSpec) to cover your changes.
    *   **Run Linter:** Ensure your code passes rubocop checks: `bundle exec rubocop`.
    *   **Update Documentation:** If your changes affect user-facing functionality or core components, update the relevant documentation (e.g., this README, `docs/` files).

6.  **Commit Your Changes:**
    Write clear, concise, and descriptive commit messages. A good commit message explains *what* was changed and *why*.
    ```bash
    git add .
    git commit -m "feat: Add new bloom categorization system"
    # or
    git commit -m "fix: Resolve n+1 query issue on bloom index page"
    ```

7.  **Push to Your Fork:**
    Push your changes to your branch on your GitHub fork:
    ```bash
    git push origin feature/your-feature-name
    ```

8.  **Create a Pull Request (PR):**
    *   Go to your forked repository on GitHub.
    *   You should see a "Compare & pull request" button or link. Click it.
    *   **Ensure the base repository is `original-repo-owner/stellarbloom-uul17wi` and the base branch is `main` (or `develop`).**
    *   **Ensure the head repository is `your-github-username/stellarbloom-uul17wi` and the compare branch is your feature branch.**
    *   Provide a detailed title and description for your Pull Request. Explain the problem it solves, the solution implemented, and any relevant context. Include screenshots or GIFs if it's a visual change.
    *   Reference any related issues (e.g., "Closes #123", "Fixes #456").

### Pull Request Guidelines

*   **One Feature/Bug Per PR:** Keep your PRs focused. If you have multiple unrelated changes, submit separate PRs.
*   **Descriptive Title:** A concise title that summarizes the PR's purpose.
*   **Clear Description:**
    *   **What problem does this PR solve?**
    *   **How does it solve it?** (Technical implementation details).
    *   **Any potential side effects or considerations?**
    *   **Screenshots/Demos:** Essential for UI/UX changes.
*   **Pass All Tests:** Your PR will not be merged unless all automated tests pass.
*   **Code Style:** Adhere to Ruby on Rails best practices and the project's `.rubocop.yml` style guide.
*   **Review Process:** Be responsive to feedback during the review process. Address comments and make necessary adjustments promptly.

### Reporting Bugs or Suggesting Features

*   **Reporting Bugs:**
    If you find a bug, please open a new issue on the GitHub Issues page.
    *   Provide a clear and concise title.
    *   Describe the steps to reproduce the bug.
    *   Explain the expected behavior and the actual observed behavior.
    *   Include any error messages, screenshots, or relevant logs.
    *   Mention your operating system, Ruby/Rails versions, and browser.

*   **Suggesting Features:**
    We love new ideas! If you have a feature request, open a new issue.
    *   Provide a clear and concise title.
    *   Describe the problem you're trying to solve or the need you're addressing.
    *   Explain how your proposed feature would work.
    *   Describe the potential benefits and impact on users.
    *   (Optional) Provide mockups or examples if applicable.

## Roadmap

StellarBloom is a continuously evolving project. Here's a glimpse into our future plans:

*   **V1.1 (Short-term):**
    *   Enhanced search filtering and sorting options.
    *   User-generated "Collections" and "Learning Pathways."
    *   Improved notification settings for users.
    *   Further UI/UX refinements based on initial user feedback.
    *   Comprehensive test coverage expansion.
*   **V1.x (Mid-term):**
    *   Implementation of collaborative editing for Blooms.
    *   Advanced analytics dashboard for authors and administrators.
    *   Integration with external APIs (e.g., citation managers, academic databases).
    *   Gamification elements (badges, leaderboards) to encourage engagement.
    *   Multi-language support (Internationalization/i18n).
*   **V2.0 (Long-term):**
    *   Dedicated mobile application development.
    *   Machine learning-powered personalized content recommendations.
    *   Robust API for third-party integrations.
    *   Decentralized knowledge graph exploration.

## Credits and Acknowledgements

StellarBloom - UUL17WI was lovingly crafted by a dedicated team as part of the Universal Undergraduate Learning Initiative, Cohort 17.

**Core Development Team:**
*   [Your Name/Team Lead] - (e.g., Lead Developer, Architect)
*   [Contributor 2 Name] - (e.g., Backend Developer, Database Specialist)
*   [Contributor 3 Name] - (e.g., Frontend Developer, UI/UX Designer)
*   [Contributor 4 Name] - (e.g., QA Engineer, Technical Writer)

**Special Thanks to:**
*   Our mentors and instructors at the UUL17WI program for their invaluable guidance and support.
*   The open-source community for providing the incredible tools and libraries that made StellarBloom possible.
*   The Contributor Covenant for providing a framework for a healthy and inclusive community.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

Thank you for your interest in StellarBloom! We hope you find it a fertile ground for knowledge and collaboration.