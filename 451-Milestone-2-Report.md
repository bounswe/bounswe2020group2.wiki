# 1 - Executive Summary

# 2 - List and status of deliverables

# 3 - Evaluation of the status of deliverables

# 4 - A detailed explanation of the challenges you met during the development, deployment, dockerizing, and CI/CD processes. (By Mehdi Saffar)

Most of the CI/CD pipeline was well setup from the previous milestone. The only change was for the backend code.

Since the email verification endpoint was implemented, around 5 more environment variables needed to be added. Since backend does not use .env files running the server started to be cumbersome since all of the environment variables needed to passed through the command line. 

With the help of Bekir Yıldırım, we added two files .env.production and .env.development into the root of backend folder. These files would be .gitignored and passed through Slack. 

I adapted the code of settings.py to look for the required environment variables in the following order:

- Attempt to get the value from environment variable
- Attempt to get the value from .env file
- Attempt to get the value from default
- If the environment variable is required throw an exception otherwise return None

I added scripts that would 

1. Copy .env.production to unencrypted-secrets/ folder
2. Encrypts files to secrets/ folder
3. During CI/CD, copy .env.production back to backend
4. Include the file in the Docker image

This not only made it easier to deploy but also to quickly share environment variables by just storing them in a file.

# 5 - API documentation

# 6 - Project plan

# 7 - User scenarios you presented during the milestone presentation.

# 8 - the code structure and group process should be documented

# 9 - Assessment of the customer presentation. What did you learn from your interaction about the status and direction of your project?

# 10 - Evaluation of tools and managing the project.

# 11 - A summary of coding work done by each team member


|         Team Member         | Contributions |
| :-------------------------: | :-----------: |
|       A. Furkan Varol       |               |
|         Aleyna Kara         |               |
|         Aslı Aykan          |               |
|         Burak Çetin         |               |
|         Furkan Nane         |               |
|        Hande Şirikçi        |               |
| Mehdi Saffar (Communicator) |               |
|      Mehmet Umut Öksüz      |               |
|      Ömer Faruk Deniz       |               |
|        Özdeniz Dolu         |               |
|       Abdullah Yıldız       |               |
|     Murat Can Bayraktar     |               |
|       Bekir Yıldırım        |               |


# 12 - Each team member should explain the unit tests committed by him/her by referring to the commit SHA 
