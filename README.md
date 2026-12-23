# Cir4Fun onboarding application – installation                                                                                                                                   
                                                                                                                                                                                    
The application runs on your own computer or server. It reads the Cir4Fun Excel                                                                                                   
workbooks, checks them, stores the data in its own database and exports it as JSON-LD.                                                                                            
Your data stays on your machine.                                                                                                                                                  
                                                                                                                                                                                    
## What you need                                                                                                                                                                  
                                                                                                                                                                                    
- **Docker Desktop** (Windows or macOS) or **Docker Engine** with the Compose plugin (Linux).                                                                                     
  Download: https://www.docker.com/products/docker-desktop/                                                                                                                       
- About 1 GB of free disk space.                                                                                                                                                  
- An internet connection for the first start (the images are downloaded once).  

To check that Docker works, open a terminal (PowerShell on Windows) and run:

```
docker compose version
```

## Installation

1. **Download this folder** and put it anywhere on your computer, e.g. `C:\cir4fun-onboarding`.

2. **Create your settings file.** Copy `.env.example` to a new file named `.env` in the
   same folder, open it with a text editor and fill in:
   - `PARTY_CODE`: a short code for your company, e.g. `SARA`. Use the same code in all
     workbooks, and keep it unchanged afterwards.
   - `PARTY_NAME`: the full name of your company.
   - `DB_PASSWORD`: a strong password of your choice for the local database.

   On Windows, make sure the file is named `.env` and not `.env.txt`.

3. **Start the application.** Open a terminal in the folder and run:                                                                                                              
                                                                                                                                                                                    
   ```                                                                                                                                                                            
   docker compose up -d                                                                                                                                                           
    ```                                                                                                                                                                            
                                                                                                                                                                                    
   The first time this takes a few minutes. Then check the status:                                                                                                                
                                                                                                                                                                                    
   ```                                                                                                                                                                            
   docker compose ps                                                                                                                                                              
   ```                                                                                                                                                                            
                                                                                                                                                                                    
   Wait until both services show `healthy`.

4. **Open the application** in your browser: http://localhost:8000
   (or the port you set as `APP_PORT`).


## Everyday use

| Task | Command (run in the folder) |
|---|---|
| Stop the application | `docker compose down` |
| Start it again | `docker compose up -d` |
| See the application log | `docker compose logs -f app` |

Stopping the application keeps your data. It is stored in a Docker volume and is
there again when you start the application.

## Updating to a new version                                                                                                                                                      
                                                                                                                                                                                    
  ```                                                                                                                                                                               
  docker compose pull                                                                                                                                                               
  docker compose up -d                                                                                                                                                              
  ```                                                                                                                                                                               
                                                                                                                                                                                    
  Your data is kept. The application updates its database automatically on start-up.                                                                                                
                                                                                                                                                                                    
## Removing the application                                                                                                                                                       
                                                                                                                                                                                    
  ```                                                                                                                                                                               
  docker compose down -v                                                                                                                                                            
  ```                                                                                                                                                                               
                                                                                                                                                                                    
  **This deletes all your data.** Use `docker compose down` (without `-v`) if you only want to stop the application.

## Troubleshooting

- **"Set PARTY_CODE in .env"** (or another value): the `.env` file is missing, misnamed
  or a value is empty. See step 2.
- **"port is already allocated"**: another program uses port 8000. Set another
  `APP_PORT` in `.env` (e.g. `8080`), run `docker compose up -d` again and open
  http://localhost:8080.
- **The page does not open**: run `docker compose ps` and wait until both services are
  `healthy`. If the application is not healthy, run `docker compose logs app` and send
  the output to your Cir4Fun contact.

  
