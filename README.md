# Spring Boot Google OAuth2 Login

## Step

1. **Create Client ID & Client Secret**  
   Go to [Google Cloud Console](https://console.cloud.google.com/) and create OAuth credentials.

2. **Watch Tutorial (Optional)**  
   This YouTube video shows how to create Client ID and Client Secret (Google):  
   [https://www.youtube.com/watch?v=D8DMj2lQMwo](https://www.youtube.com/watch?v=D8DMj2lQMwo)

3. **Configure application.properties (or application.yml)**  
   Add your credentials into `src/main/resources/application.properties`:

   ```properties
   spring.security.oauth2.client.registration.google.client-id=your-google-cloud-client-id
   spring.security.oauth2.client.registration.google.client-secret=your-google-cloud-client-secret
   spring.security.oauth2.client.registration.google.scope=openid,profile,email
   spring.security.oauth2.client.provider.google.issuer-uri=https://accounts.google.com

4. **Run the project**  
   mvn spring-boot:run

5. **Open the application**  
   http://localhost:8080

✅ After login with Google, you will be redirected to /home.