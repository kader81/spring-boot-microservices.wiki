# How to pass custom headers using Feign client ( Feign Request interceptor)

## **Feign Client example: **

There are multiple ways to invoke microservices from another microservice. One way is via. Netflix Feign client. When we invoke microservice from another microservice -  you might need to pass on multiple header related variables in the request. Only limited documentation is available in the public domain on passing custom header in feign calls.

This code snippet will help in calling feign client enabled microservices with custom header.

Our Scenario: Microservice service1 calls service2 from another domain and service1 & service2 are protected with OAuth. You need to pass on the Auth-token to Service2 in the header. Service1 calls Service2 via Feign client. Limited documentation is available for custom header propogation when calling Feign client. Below example will give you some idea on passing the header value. By default - Feign calls will be coupled with Hystrix. If you wrap the calls in hystrix - it will run in separate thread compared to parent thread, so it will not copy the local storage from parent thread. 

#1) In application.yml file of Service 1 - you need to include the parameter

       feign:
        hystrix:
          enabled: false
  
Above setting will disable coupling of Hystrix calls with Feign. But this settings comes with disadvantage that hystrix fallback will not be applicable for the feign calls in your ecosystem. If you want hystrix methods for Feign calls - you have to look into Hystrix concurrency strategy and code around so that local from parent thread is seen in hystrix threads as well.  

#2) Feign call - Include custom configuration class. Main takeaway in the below is the configuration parameter. By defining configuration for each service - headers or parameters that we need to pass will vary. 

    @FeignClient(name="service2", configuration = service2Configuration.class)
    public interface service2FeignClient {
        @RequestMapping(
               method = RequestMethod.GET,
               value="/v1/service2/{serviceId}/details/",
               consumes="application/json")
           service2 getservice2Details(@PathVariable("serviceId") String serviceId);
    }

#3) Feign interceptor - Build custom interceptor to include header in the feign call
      
      @Configuration
      public class service2Configuration {
          @Bean
          public RequestInterceptor feignintercept() {
              return new RequestInterceptor() {
               @Override
               public void apply(RequestTemplate requestTemplate) {
                      System.out.println("Inside Feign configuration interceptor");
                      /* I already have the auth token in the the below variable */  
                      System.out.println("Header inside interceptor "+ UserContextHolder.getContext().getAuthToken());
                      /* Setting the auth token in the request template */
                      requestTemplate.header("Authorization", UserContextHolder.getContext().getAuthToken());
                  }
               };
          }
       }

Above 3 steps will help you to pass on the custom header variables. It can be extended to include multiple header attributes. 






