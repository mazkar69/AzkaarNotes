# AzkaarNotes

A developer knowledge base — markdown documentation, deployment guides, and reusable code snippets for DevOps, full-stack development, and cloud workflows.

This is a notes repository, not an application: there is no package manifest, build step, or test suite. Every guide is written to be followed (or copy-pasted from) while working on a real machine.

---

## Repository Structure

```
AzkaarNotes/
├── deployment/          # All deployment guides
│   ├── apache/          # Apache web server deployments
│   ├── nginx/           # Nginx web server deployments
│   ├── docker/          # Docker containerized services
│   └── github/          # GitHub Actions CI/CD workflows
├── ubuntu/              # Linux server administration & setup
├── cloud/
│   └── aws/             # AWS guides (EBS, EC2, S3, IAM, RDS, CloudFront)
├── docs/                # Development topic documentation
│   ├── ffmpeg/          # FFmpeg commands & usage
│   ├── git/             # Git commands, workflows & account setup
│   ├── javascript/      # JavaScript advanced notes & interview prep
│   ├── nodejs/          # Node.js middleware & backend patterns
│   ├── ssh/             # SSH, SCP, SFTP guides
│   ├── systemDesign/    # System design notes (3 parts)
│   └── typescript/      # TypeScript learning notes
├── reactjs/             # React.js components & utility snippets
├── database/            # Database guides (MongoDB, Redis)
├── references/          # General reference docs, APIs, notes
├── linux-nginx-nodejs-performance-notes.md   # High-traffic tuning deep dive
└── .github/             # GitHub & Copilot configuration
```

---

## Deployment Guides

### Apache (`deployment/apache/`)
| Guide | Description |
|-------|-------------|
| [Apache_Deploy_NodeExpress_Github.md](deployment/apache/Apache_Deploy_NodeExpress_Github.md) | Node/Express with Apache & GitHub |
| [Apache_Deploy_NodeExpress.md](deployment/apache/Apache_Deploy_NodeExpress.md) | Node/Express with Apache |
| [Apache_Deploy_React_Vue_Next_Nuxt_Github.md](deployment/apache/Apache_Deploy_React_Vue_Next_Nuxt_Github.md) | React/Vue/Next/Nuxt with Apache & GitHub |
| [Apache_Deploy_NextJS_Github.md](deployment/apache/Apache_Deploy_NextJS_Github.md) | Next.js with Apache & GitHub |
| [Apache_Deploy_NuxtJS_Github.md](deployment/apache/Apache_Deploy_NuxtJS_Github.md) | Nuxt.js with Apache & GitHub |
| [Apache_Deploy_Laravel_Github.md](deployment/apache/Apache_Deploy_Laravel_Github.md) | Laravel with Apache & GitHub |
| [Apache_Deploy_Laravel.md](deployment/apache/Apache_Deploy_Laravel.md) | Laravel with Apache |
| [Apache_Deploy_Django_Github.md](deployment/apache/Apache_Deploy_Django_Github.md) | Django with Apache & GitHub |
| [Apache_Deploy_Django.md](deployment/apache/Apache_Deploy_Django.md) | Django with Apache |
| [Apache_Deploy_HTML_Static_Github.md](deployment/apache/Apache_Deploy_HTML_Static_Github.md) | Static HTML with Apache & GitHub |

### Nginx (`deployment/nginx/`)
| Guide | Description |
|-------|-------------|
| [Nginx_Deploy_NodeExpress.md](deployment/nginx/Nginx_Deploy_NodeExpress.md) | Node/Express with Nginx |
| [Nginx_Deploy_NextJS.md](deployment/nginx/Nginx_Deploy_NextJS.md) | Next.js with Nginx |
| [Nginx_Deploy_NuxtJS.md](deployment/nginx/Nginx_Deploy_NuxtJS.md) | Nuxt.js with Nginx |
| [Nginx_Deploy_React_Vue.md](deployment/nginx/Nginx_Deploy_React_Vue.md) | React/Vue with Nginx |
| [Nginx_Deploy_Laravel.md](deployment/nginx/Nginx_Deploy_Laravel.md) | Laravel with Nginx |
| [Nginx_Deploy_Django.md](deployment/nginx/Nginx_Deploy_Django.md) | Django with Nginx |
| [Nginx_Deploy_HTML_Static_Github.md](deployment/nginx/Nginx_Deploy_HTML_Static_Github.md) | Static HTML with Nginx & GitHub |
| [Nginx_Deploy_PHP_Project.md](deployment/nginx/Nginx_Deploy_PHP_Project.md) | PHP project with Nginx |
| [Nginx_Configure_PHP.md](deployment/nginx/Nginx_Configure_PHP.md) | Configure PHP with Nginx |
| [Nginx_Create_Sites_Available.md](deployment/nginx/Nginx_Create_Sites_Available.md) | Create Nginx sites-available config |
| [Nginx_SSL_Cert.md](deployment/nginx/Nginx_SSL_Cert.md) | SSL certificate for Nginx |
| [Nginx_LEMP_Stack_Installation.md](deployment/nginx/Nginx_LEMP_Stack_Installation.md) | LEMP stack installation |
| [Nginx_Install_PhpMyAdmin.md](deployment/nginx/Nginx_Install_PhpMyAdmin.md) | phpMyAdmin on Nginx |
| [Nginx_Password_Protected_Website.md](deployment/nginx/Nginx_Password_Protected_Website.md) | Password-protect a site on Nginx |
| [Nginx_Point_Domain_Host_HTML_Website.md](deployment/nginx/Nginx_Point_Domain_Host_HTML_Website.md) | Point domain to Nginx site |
| [Nginx_Setup_Window.md](deployment/nginx/Nginx_Setup_Window.md) | Nginx setup on Windows |
| [Nginx_WWW_Redirect.md](deployment/nginx/Nginx_WWW_Redirect.md) | Nginx www redirect config |
| [Nginx_PhpMyAdmin_Ubuntu.md](deployment/nginx/Nginx_PhpMyAdmin_Ubuntu.md) | phpMyAdmin on Ubuntu |
| [Nginx_WordPress_Setup.md](deployment/nginx/Nginx_WordPress_Setup.md) | WordPress setup on Nginx |
| [Nginx_Rate_Limiting.md](deployment/nginx/Nginx_Rate_Limiting.md) | Nginx rate limiting & throttling |
| [Nginx_AAA_Notes.md](deployment/nginx/Nginx_AAA_Notes.md) | Nginx configuration, performance & security checklist |
| [Nginx_Deploy_Onion_Site_I.md](deployment/nginx/Nginx_Deploy_Onion_Site_I.md) | Hosting a Tor hidden service (.onion site) |
| [Nginx_Deploy_Onion_Site_II.md](deployment/nginx/Nginx_Deploy_Onion_Site_II.md) | Hosting multiple `.onion` sites on one server |

### Docker (`deployment/docker/`)
| Guide | Description |
|-------|-------------|
| [Docker_Install.md](deployment/docker/Docker_Install.md) | Install Docker |
| [Docker_Basic_1.md](deployment/docker/Docker_Basic_1.md) | Docker basics - Part 1 |
| [Docker_Basic_2.md](deployment/docker/Docker_Basic_2.md) | Docker basics - Part 2 |
| [Docker_Compose.md](deployment/docker/Docker_Compose.md) | Docker Compose multi-container setup |
| [Docker_MongoDB_Installation.md](deployment/docker/Docker_MongoDB_Installation.md) | MongoDB via Docker |
| [Docker_Redis_Installation.md](deployment/docker/Docker_Redis_Installation.md) | Redis via Docker |
| [Docker_Nginx_Installation.md](deployment/docker/Docker_Nginx_Installation.md) | Nginx via Docker |
| [Docker_Nginx.conf](deployment/docker/Docker_Nginx.conf) | Sample Nginx config for Docker |

### GitHub Actions (`deployment/github/`)
CI/CD pipelines as ready-to-copy workflow files.

| Guide | Description |
|-------|-------------|
| [Github_Workflows_Nodejs.md](deployment/github/Github_Workflows_Nodejs.md) | Node.js / Express deploy to AWS EC2 |
| [Github_Workflows_Nextjs.md](deployment/github/Github_Workflows_Nextjs.md) | Next.js deploy to AWS EC2 |
| [Github_Workflows_React.md](deployment/github/Github_Workflows_React.md) | React (Vite / CRA) deploy to AWS EC2 |
| [Github_Workflows_Docker.md](deployment/github/Github_Workflows_Docker.md) | Docker build & deploy |
| [Github_Workflows_Monorepo.md](deployment/github/Github_Workflows_Monorepo.md) | Monorepo deploy (frontend + backend) |
| [Github_Workflows_CI_Testing.md](deployment/github/Github_Workflows_CI_Testing.md) | CI pipeline — lint, test, type check |
| [Github_Workflows_MongoDB_Backup.md](deployment/github/Github_Workflows_MongoDB_Backup.md) | MongoDB backup to AWS S3 |

---

## Server Administration (`ubuntu/`)

Linux server setup, security, databases, and package installation for Ubuntu.

| File | Description |
|------|-------------|
| [Ubuntu_Fresh_Instance_Commands.md](ubuntu/Ubuntu_Fresh_Instance_Commands.md) | Fresh server initial setup commands |
| [Ubuntu_Set_Timezone.md](ubuntu/Ubuntu_Set_Timezone.md) | Set server timezone |
| [Ubuntu_UFW_Firewall_Setup.md](ubuntu/Ubuntu_UFW_Firewall_Setup.md) | UFW firewall setup |
| [Ubuntu_Fail2ban_Security.md](ubuntu/Ubuntu_Fail2ban_Security.md) | Fail2ban security setup |
| [Ubuntu_SSL_Cert_Apache2.md](ubuntu/Ubuntu_SSL_Cert_Apache2.md) | SSL certificate for Apache2 |
| [Ubuntu_LAMP_Stack_Installation.md](ubuntu/Ubuntu_LAMP_Stack_Installation.md) | LAMP stack installation |
| [Ubuntu_LEMP_Stack_Installation.md](ubuntu/Ubuntu_LEMP_Stack_Installation.md) | LEMP stack installation |
| [Ubuntu_Install_Node_NPM.md](ubuntu/Ubuntu_Install_Node_NPM.md) | Install Node.js & NPM |
| [Ubuntu_Install_Composer.md](ubuntu/Ubuntu_Install_Composer.md) | Install Composer |
| [Ubuntu_Install_Config_MongoDB.md](ubuntu/Ubuntu_Install_Config_MongoDB.md) | Install & configure MongoDB |
| [Ubuntu_Install_PhpMyAdmin_Apache.md](ubuntu/Ubuntu_Install_PhpMyAdmin_Apache.md) | phpMyAdmin on Apache |
| [Ubuntu_PM2_Process_Manager.md](ubuntu/Ubuntu_PM2_Process_Manager.md) | PM2 process manager |
| [Ubuntu_Secure_MySQL.md](ubuntu/Ubuntu_Secure_MySQL.md) | Secure MySQL installation |
| [Ubuntu_Assign_MySQL_DB_To_User.md](ubuntu/Ubuntu_Assign_MySQL_DB_To_User.md) | Assign MySQL DB to user |
| [Ubuntu_Create_MongoDB_User.md](ubuntu/Ubuntu_Create_MongoDB_User.md) | Create MongoDB user |
| [Ubuntu_Import_Export_SQL_File.md](ubuntu/Ubuntu_Import_Export_SQL_File.md) | Import/export SQL files |
| [Ubuntu_Point_Domain_Host_HTML_Website.md](ubuntu/Ubuntu_Point_Domain_Host_HTML_Website.md) | Point domain to HTML website |
| [Ubuntu_Disable_Dir_Browsing_Apache.md](ubuntu/Ubuntu_Disable_Dir_Browsing_Apache.md) | Disable directory browsing on Apache |
| [Ubuntu_Password_Protected_Website_Apache.md](ubuntu/Ubuntu_Password_Protected_Website_Apache.md) | Password-protect website on Apache |
| [Ubuntu_Remove_Apache2.md](ubuntu/Ubuntu_Remove_Apache2.md) | Remove Apache2 |
| [Ubuntu_Linux_User_SSH_Notes.md](ubuntu/Ubuntu_Linux_User_SSH_Notes.md) | Linux user & SSH notes |
| [Ubuntu_Samba_Configuration_Windows.md](ubuntu/Ubuntu_Samba_Configuration_Windows.md) | Samba configuration for Windows |
| [Ubuntu_Part_1.md](ubuntu/Ubuntu_Part_1.md) | Ubuntu general notes - Part 1 |
| [Ubuntu_Part_2.md](ubuntu/Ubuntu_Part_2.md) | Ubuntu general notes - Part 2 |

---

## Cloud (`cloud/aws/`)

| Guide | Description |
|-------|-------------|
| [AWS_EBS_Attach.md](cloud/aws/AWS_EBS_Attach.md) | Attach EBS volume to EC2 |
| [AWS_EBS_Resize.md](cloud/aws/AWS_EBS_Resize.md) | Resize EBS volume |
| [AWS_EC2_Setup.md](cloud/aws/AWS_EC2_Setup.md) | EC2 instance launch & configuration |
| [AWS_S3_File_Upload.md](cloud/aws/AWS_S3_File_Upload.md) | S3 file upload with Node.js |
| [AWS_Download_S3_Images.md](cloud/aws/AWS_Download_S3_Images.md) | Download images from an S3 bucket via AWS CLI |
| [AWS_IAM_Roles.md](cloud/aws/AWS_IAM_Roles.md) | IAM users, roles & policies |
| [AWS_CloudFront_CDN.md](cloud/aws/AWS_CloudFront_CDN.md) | CloudFront CDN setup |
| [AWS_RDS_Setup.md](cloud/aws/AWS_RDS_Setup.md) | RDS database setup & connection |

---

## Documentation (`docs/`)

| Topic | File |
|-------|------|
| Vite | [basics_of_vite.md](docs/basics_of_vite.md) |
| HTTP Content Types | [Content_Type.md](docs/Content_Type.md) |
| Copilot Custom Chat | [Copilot_Custom_Chat.md](docs/Copilot_Custom_Chat.md) |
| Environment Variables | [Environment_Variables.md](docs/Environment_Variables.md) |
| Framer Motion | [Framer_Motion.md](docs/Framer_Motion.md) |
| JWT Authentication | [JWT_Authentication.md](docs/JWT_Authentication.md) |
| PowerShell Deploy Shortcut | [PowerShell_Deploy_Shortcut_Setup.md](docs/PowerShell_Deploy_Shortcut_Setup.md) |
| React Performance | [React_Performance_Tips.md](docs/React_Performance_Tips.md) |
| Redux Toolkit | [redux_toolkit.md](docs/redux_toolkit.md) |
| REST API Best Practices | [REST_API_Best_Practices.md](docs/REST_API_Best_Practices.md) |
| Smartphone & Laptop Terms | [Smartphone_Terms.md](docs/Smartphone_Terms.md) |
| Tailwind CSS v4 | [TailwindCSS-v4-Configuration-Notes.md](docs/TailwindCSS-v4-Configuration-Notes.md) |
| WebSockets / Socket.IO | [WebSockets_SocketIO.md](docs/WebSockets_SocketIO.md) |
| Zod Validation | [Zod_Validation.md](docs/Zod_Validation.md) |

### JavaScript (`docs/javascript/`)
| File | Description |
|------|-------------|
| [JavaScript_Advanced_Part_1.md](docs/javascript/JavaScript_Advanced_Part_1.md) | Closures, scope, first-class functions, `this` |
| [JavaScript_Advanced_Part_2.md](docs/javascript/JavaScript_Advanced_Part_2.md) | Compilation, JS engine, event loop, memory management |
| [JavaScript_Interview_Question_Part_1.md](docs/javascript/JavaScript_Interview_Question_Part_1.md) | Interview questions — Part 1 |
| [JavaScript_Interview_Question_Part_2.md](docs/javascript/JavaScript_Interview_Question_Part_2.md) | Interview questions — Part 2 |

### System Design (`docs/systemDesign/`)
| File | Description |
|------|-------------|
| [System_Design_Part_1.md](docs/systemDesign/System_Design_Part_1.md) | Foundations & data |
| [System_Design_Part_2.md](docs/systemDesign/System_Design_Part_2.md) | APIs, performance & reliability |
| [System_Design_Part_3.md](docs/systemDesign/System_Design_Part_3.md) | Patterns, DevOps & interview mastery |

### Node.js (`docs/nodejs/`)
Express.js middleware and backend patterns, each with drop-in code.

| File | Description |
|------|-------------|
| [Auth_Token.md](docs/nodejs/Auth_Token.md) | Authentication token flow (web + mobile) |
| [Protect_Middleware.md](docs/nodejs/Protect_Middleware.md) | JWT auth protection middleware |
| [Async_Handler.md](docs/nodejs/Async_Handler.md) | Async/await error wrapper for Express |
| [Error_Handler.md](docs/nodejs/Error_Handler.md) | Global error handler + 404 middleware |
| [Connect_DB.md](docs/nodejs/Connect_DB.md) | MongoDB connection with Mongoose |
| [Cryptography.md](docs/nodejs/Cryptography.md) | AES encryption/decryption |
| [File_Upload.md](docs/nodejs/File_Upload.md) | Multer file uploads |
| [Generate_OTP.md](docs/nodejs/Generate_OTP.md) | OTP generation |
| [OTP_Security.md](docs/nodejs/OTP_Security.md) | OTP verification & security |
| [Pagination.md](docs/nodejs/Pagination.md) | MongoDB pagination with filters |
| [Rate_Limiter.md](docs/nodejs/Rate_Limiter.md) | Rate limiting middleware |

### Git (`docs/git/`)
| File | Description |
|------|-------------|
| [Git_Commands_Cheatsheet.md](docs/git/Git_Commands_Cheatsheet.md) | Git commands reference |
| [Git_Workflow_Branching.md](docs/git/Git_Workflow_Branching.md) | Branching strategies & workflows |
| [Git_GitHub_Actions.md](docs/git/Git_GitHub_Actions.md) | GitHub Actions complete guide |
| [Git_Add_Multiple_GitHub_Account.md](docs/git/Git_Add_Multiple_GitHub_Account.md) | Multiple GitHub accounts on one machine |

### TypeScript (`docs/typescript/`)
| File | Description |
|------|-------------|
| [TypeScript_1_Basics.md](docs/typescript/TypeScript_1_Basics.md) | Types, interfaces, generics basics |
| [TypeScript_2_Class_Object.md](docs/typescript/TypeScript_2_Class_Object.md) | Classes and interfaces |
| [TypeScript_3_Advance_Concept.md](docs/typescript/TypeScript_3_Advance_Concept.md) | Advanced type-system concepts |

### FFmpeg (`docs/ffmpeg/`)
| File | Description |
|------|-------------|
| [ffmpeg_commands.md](docs/ffmpeg/ffmpeg_commands.md) | FFmpeg complete command reference |
| [ffmpeg_command.txt](docs/ffmpeg/ffmpeg_command.txt) | Plain-text FFmpeg command list |

### SSH (`docs/ssh/`)
| File | Description |
|------|-------------|
| [SSH_Generate_Keys.md](docs/ssh/SSH_Generate_Keys.md) | Generate SSH key pairs (Windows & Linux) |
| [ssh_key_setup.md](docs/ssh/ssh_key_setup.md) | Passwordless server access setup |
| [ssh_aliases.md](docs/ssh/ssh_aliases.md) | SSH config aliases (Windows) |
| [SSH_SCP_SFTP_Notes.md](docs/ssh/SSH_SCP_SFTP_Notes.md) | SCP & SFTP quick reference |

---

## React.js (`reactjs/`)

React.js components and utility snippets.

| File | Description |
|------|-------------|
| [apiResponse.js](reactjs/apiResponse.js) | Standardized API response helper |
| [debouncing.js](reactjs/debouncing.js) | Debounce function |
| [SelectCity.jsx](reactjs/SelectCity.jsx) | City selector React component |
| [slugify.js](reactjs/slugify.js) | URL slug generator |
| [validators.js](reactjs/validators.js) | Input validation utilities |

---

## Database (`database/`)

Database guides and usage patterns.

| File | Description |
|------|-------------|
| [MongoDB_Aggregation.md](database/MongoDB_Aggregation.md) | MongoDB aggregation pipeline guide |
| [MongoDB_Backup.md](database/MongoDB_Backup.md) | MongoDB backup & restore guide |
| [Redis_Usage.md](database/Redis_Usage.md) | Redis caching patterns with Node.js |

---

## References (`references/`)

| File | Description |
|------|-------------|
| [npm_package_reference.md](references/npm_package_reference.md) | npm package reference list |
| [useful_apis.md](references/useful_apis.md) | Collection of useful APIs |
| [useful_links_and_notes.md](references/useful_links_and_notes.md) | Useful links & dev notes |
| [deployment-setup.md](references/deployment-setup.md) | Node.js deployment setup notes |
| [Linux_Commands_Cheatsheet.md](references/Linux_Commands_Cheatsheet.md) | Essential Linux commands reference |
| [Regex_Cheatsheet.md](references/Regex_Cheatsheet.md) | Regular expressions quick reference |
| [country_notes.md](references/country_notes.md) | Phone validation, country flags & country data |
| [countriesData.json](references/countriesData.json) | Countries JSON data |

---

## Root-Level Guides

| File | Description |
|------|-------------|
| [linux-nginx-nodejs-performance-notes.md](linux-nginx-nodejs-performance-notes.md) | Handling high traffic on Nginx + Node.js — TCP queues, workers, caching, tuning |
| [ubuntu/README.md](ubuntu/README.md) | Index of the Ubuntu server administration guides |
| [.github/copilot-instructions.md](.github/copilot-instructions.md) | Copilot instructions — folder layout, file naming and doc structure rules |

---

## Conventions

- **Folders** are lowercase: `deployment/`, `ubuntu/`, `cloud/`, `docs/`, `database/`, `references/`.
- **Markdown files** use a technology prefix and `First_Letter_Cap` words — e.g. `Nginx_Deploy_NextJS.md`, `AWS_EBS_Resize.md`, `MongoDB_Aggregation.md`.
- **`reactjs/`** components are PascalCase (`SelectCity.jsx`); utility snippets are camelCase (`slugify.js`).
- **Shell commands** are documented as a `Syntax:` / `Example:` pair so the placeholder and a real value are both visible:

  ```sh
  Syntax:- sudo ufw allow <PORT>/tcp
  Example:- sudo ufw allow 22/tcp
  ```

- **Deployment guides** share the same order: stack title → prerequisites/versions → DNS & domain table → numbered commands → verification commands.
- **Long documents** open with a Table of Contents.


