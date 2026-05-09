# Privacy Policy for FloraModHelper                                                                                       
                                                                                                                          
  **Last updated: May 9, 2026**                                                                                             
   
  FloraModHelper ("the App") is a subreddit moderation tool built on the                                                    
  [Reddit Developer Platform (Devvit)](https://developers.reddit.com).                                                    
  This Privacy Policy explains what data the App processes, how it is used,                                                 
  and how it is protected.                                                                                                  
   
  ---                                                                                                                       
                                                                                                                          
  ## 1. Who Controls the App                                                                                                
   
  FloraModHelper is configured and operated by the moderators of each subreddit                                             
  where it is installed. The app developer provides the software; the subreddit                                           
  moderators are responsible for enabling features and setting configuration.                                               
                                                                                                                          
  ---                                                                                                                       
                                                                                                                          
  ## 2. Data the App Processes                                                                                              
   
  The App processes publicly available Reddit data delivered by the Reddit                                                  
  platform in response to subreddit events (new post, new comment, mod action,                                            
  modmail). This includes:                                                                                                  
   
  | Data | Purpose |                                                                                                        
  |---|---|                                                                                                               
  | Post ID, title, permalink, flair | Identify and track posts |                                                           
  | Author username, karma, account age, profile bio | Suspicious account detection |                                       
  | Author flair | Whitelist check (skip trusted users) |                                                                   
  | Comment count and comment author usernames | Comment activity monitoring |                                              
  | Post submission timestamps per user | Post rate limiting |                                                              
                                                                                                                            
  The App does **not** collect passwords, email addresses, private messages,                                                
  or any data beyond what Reddit delivers through its platform triggers.                                                    
                                                                                                                            
  ---                                                                                                                     
                                                                                                                            
  ## 3. How Data Is Stored                                                                                                

  All data is stored in Reddit's built-in key-value store (Redis), scoped                                                   
  exclusively to the subreddit where the App is installed. No data is stored
  on external servers by the App itself.                                                                                    
                                                                                                                          
  Stored data includes:                                                                                                     
                                                                                                                          
  - Post metadata (ID, title, URL, author) — used for comment baseline tracking                                             
  - Per-user post timestamps — automatically deleted after 24 hours                                                       
  - Alert and modmail history — viewable only by subreddit moderators                                                       
  - Suspicious account review comments — deleted automatically when a moderator approves a post                             
                                                                                                                            
  ---                                                                                                                       
                                                                                                                            
  ## 4. External Data Transfers                                                                                           

  If the subreddit moderators configure the optional **Telegram Alerts** feature,                                           
  certain event details (subreddit name, author username, post title, and a link
  to the post) are sent to the Telegram Bot API (`api.telegram.org`) when a                                                 
  rate limit violation or suspicious account is detected.                                                                   
                                                                                                                            
  This feature is **disabled by default** and only active when explicitly                                                   
  enabled and configured by the subreddit's moderators using their own                                                    
  Telegram bot credentials.                                                                                                 
                                                                                                                          
  No data is sent to any other external service.                                                                            
                                                                                                                          
  ---

  ## 5. Data Sharing                                                                                                        
   
  The App does not sell, rent, or share user data with third parties.                                                       
  Data is used solely to perform the moderation functions described in this policy.                                       
                                                                                                                            
  ---
                                                                                                                            
  ## 6. Data Retention                                                                                                    

  - Per-user post timestamps: deleted automatically after 24 hours                                                          
  - Suspicious account review data: deleted when a moderator approves the post (up to 30 days max)
  - Post snapshots and alert history: retained while the App is installed on the subreddit                                  
                                                                                                                            
  When the App is uninstalled from a subreddit, Reddit's platform removes the                                               
  associated Redis data.                                                                                                    
                                                                                                                            
  ---
                                                                                                                            
  ## 7. Your Rights                                                                                                       

  Reddit users may request information about or deletion of data held about them                                            
  by contacting the moderators of the subreddit where the App is installed,
  or by reaching out via the contact information below.                                                                     
                                                                                                                          
  ---                                                                                                                       
                                                                                                                          
  ## 8. Changes to This Policy                                                                                              
   
  This policy may be updated from time to time. The "Last updated" date at the                                              
  top of this document reflects the most recent revision.                                                                 
                                                                                                                            
  ---
                                                                                                                            
  ## 9. Contact                                                                                                           

  For questions about this Privacy Policy, open an issue in this repository
  or contact the app developer via Reddit.
