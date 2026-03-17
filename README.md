# collabops-design-tokens

Step 1: GitHub PAT 발급 (1회)                                                                                                               
  - GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
  - write:packages, read:packages 권한 체크                                                                                                   
  - 토큰 복사해두기                                               
                                                                                                                                              
  Step 2: 로그인 (1회)                                                                                                                        
  npm login --registry=https://npm.pkg.github.com --scope=@collabops                                                                          
  # Username: GitHub 유저네임                                                                                                                 
  # Password: 방금 만든 PAT                                                                                                                   
  # Email: GitHub 이메일                                                                                                                      
                                                                                                                                              
  Step 3: 퍼블리시                                                                                                                            
  cd packages/design-tokens                                                                                                                   
  npm publish                                                     
                                                                                                   
