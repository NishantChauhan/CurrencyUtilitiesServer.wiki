## Project Structure
```html
\---CurrencyUtilities					
    +---.github                                         --> CI workflow for github
    |   \---workflows                                   
    +---.mvn                                            --> MVN Wrapper for build
    |   \---wrapper                                     
    +---jenkins                                         --> Jenkins Script for docker deployment
    |   \---scripts                                     
    \---src                                             
        +---main                                        
        |   +---java                                    
        |   |   \---com                                 
        |   |       \---nishant                         
        |   |           \---springboot                  
        |   |               \---currencyutilities       
        |   |                   +---configuration       
        |   |                   |   \---common          --> Common Utility Functions and Constants
        |   |                   |       \---constants   
        |   |                   +---local               --> Local Server Stubbing Actual API
        |   |                   |   +---commonutils     
        |   |                   |   \---restcontroller  
        |   |                   +---model               --> Application Data Model 
        |   |                   |   \---errorhandling   --> Error Objects
        |   |                   \---restcontrollers     --> Application REST Controllers
        |   |                       +---advice          --> Global Advice e.g. Exception Handling
        |   |                       +---feignclients    --> Feign Clients to invoke Actual API
        |   |                       \---interceptors    --> To intercept HTTP Requests
        |   \---resources                               
        |       +---META-INF                            
        |       +---postman                             --> Sample Collection to Test 
        |       \---samples                             --> Sample Responses
        |           \---fixer                           
        \---test                                        --> Test Suite
            \---java                                    
                \---com                                 
                    \---nishant                         
                        \---springboot                  
                            \---currencyutilities       
```