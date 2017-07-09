# Below are the logs generated for each REST call
2017-07-08 19:00:03.277 DEBUG 556 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : DispatcherServlet with name 'dispatcherServlet' processing GET request for ##[/person/find/Hemonth]
2017-07-08 19:00:03.277 DEBUG 556 --- [nio-8080-exec-1] s.w.s.m.m.a.RequestMappingHandlerMapping : Looking up handler method for path /person/find/Hemonth
2017-07-08 19:00:03.278 DEBUG 556 --- [nio-8080-exec-1] s.w.s.m.m.a.RequestMappingHandlerMapping : Returning handler method [public java.util.List<com.hemonth.entity.Person> com.hemonth.controller.PersonController.find(java.lang.String)]
2017-07-08 19:00:03.278 DEBUG 556 --- [nio-8080-exec-1] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'personController'
2017-07-08 19:00:03.278 DEBUG 556 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Last-Modified value for [/person/find/Hemonth] is: -1
2017-07-08 19:00:03.278 DEBUG 556 --- [nio-8080-exec-1] o.j.s.OpenEntityManagerInViewInterceptor : Opening JPA EntityManager in OpenEntityManagerInViewInterceptor
2017-07-08 19:00:03.281 DEBUG 556 --- [nio-8080-exec-1] o.s.orm.jpa.JpaTransactionManager        : Found thread-bound EntityManager [org.hibernate.jpa.internal.EntityManagerImpl@345b29e] for JPA transaction
2017-07-08 19:00:03.281 DEBUG 556 --- [nio-8080-exec-1] o.s.orm.jpa.JpaTransactionManager        : Creating new transaction with name [com.hemonth.dao.PersonDao.find]: PROPAGATION_REQUIRED,ISOLATION_DEFAULT; ''
2017-07-08 19:00:03.281 DEBUG 556 --- [nio-8080-exec-1] o.s.orm.jpa.JpaTransactionManager        : Exposing JPA transaction as JDBC transaction [org.springframework.orm.jpa.vendor.HibernateJpaDialect$HibernateConnectionHandle@77a262e]
2017-07-08 19:00:03.285 DEBUG 556 --- [nio-8080-exec-1] o.s.orm.jpa.JpaTransactionManager        : Initiating transaction commit
2017-07-08 19:00:03.285 DEBUG 556 --- [nio-8080-exec-1] o.s.orm.jpa.JpaTransactionManager        : Committing JPA transaction on EntityManager [org.hibernate.jpa.internal.EntityManagerImpl@345b29e]
2017-07-08 19:00:03.285 DEBUG 556 --- [nio-8080-exec-1] o.s.orm.jpa.JpaTransactionManager        : Not closing pre-bound JPA EntityManager after transaction
2017-07-08 19:00:03.286 DEBUG 556 --- [nio-8080-exec-1] m.m.a.RequestResponseBodyMethodProcessor : Written [[com.hemonth.entity.Person@225747ea]] as "application/json" using [org.springframework.http.converter.json.GsonHttpMessageConverter@af91a64]
2017-07-08 19:00:03.286 DEBUG 556 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Null ModelAndView returned to DispatcherServlet with name 'dispatcherServlet': assuming HandlerAdapter completed request handling
2017-07-08 19:00:03.287 DEBUG 556 --- [nio-8080-exec-1] o.j.s.OpenEntityManagerInViewInterceptor : Closing JPA EntityManager in OpenEntityManagerInViewInterceptor
2017-07-08 19:00:03.287 DEBUG 556 --- [nio-8080-exec-1] o.s.orm.jpa.EntityManagerFactoryUtils    : Closing JPA EntityManager
2017-07-08 19:00:03.288 DEBUG 556 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Successfully completed request
--------------------------------------------------------------------------------------------------------------------------
-----------------------------------
# When second rest call was made querying for the same person hemonth, it returns cache object
2017-07-08 19:00:38.905 DEBUG 556 --- [nio-8080-exec-9] o.s.web.servlet.DispatcherServlet        : DispatcherServlet with name 'dispatcherServlet' processing GET request for ## **[/person/find/Hemonth]**
2017-07-08 19:00:38.905 DEBUG 556 --- [nio-8080-exec-9] s.w.s.m.m.a.RequestMappingHandlerMapping : Looking up handler method for path /person/find/Hemonth
2017-07-08 19:00:38.907 DEBUG 556 --- [nio-8080-exec-9] s.w.s.m.m.a.RequestMappingHandlerMapping : Returning handler method [public java.util.List<com.hemonth.entity.Person> com.hemonth.controller.PersonController.find(java.lang.String)]
2017-07-08 19:00:38.907 DEBUG 556 --- [nio-8080-exec-9] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'personController'
2017-07-08 19:00:38.907 DEBUG 556 --- [nio-8080-exec-9] o.s.web.servlet.DispatcherServlet        : Last-Modified value for [/person/find/Hemonth] is: -1
2017-07-08 19:00:38.907 DEBUG 556 --- [nio-8080-exec-9] o.j.s.OpenEntityManagerInViewInterceptor : Opening JPA EntityManager in OpenEntityManagerInViewInterceptor
2017-07-08 19:00:38.912 DEBUG 556 --- [nio-8080-exec-9] m.m.a.RequestResponseBodyMethodProcessor : Written [[com.hemonth.entity.Person@225747ea]] as "application/json" using [org.springframework.http.converter.json.GsonHttpMessageConverter@af91a64]
2017-07-08 19:00:38.912 DEBUG 556 --- [nio-8080-exec-9] o.s.web.servlet.DispatcherServlet        : Null ModelAndView returned to DispatcherServlet with name 'dispatcherServlet': assuming HandlerAdapter completed request handling
2017-07-08 19:00:38.912 DEBUG 556 --- [nio-8080-exec-9] o.j.s.OpenEntityManagerInViewInterceptor : Closing JPA EntityManager in OpenEntityManagerInViewInterceptor
2017-07-08 19:00:38.913 DEBUG 556 --- [nio-8080-exec-9] o.s.orm.jpa.EntityManagerFactoryUtils    : Closing JPA EntityManager
2017-07-08 19:00:38.913 DEBUG 556 --- [nio-8080-exec-9] o.s.web.servlet.DispatcherServlet        : Successfully completed request
-------------------------------------------------------------------------------------------------------------------------------------------------------------
# I have now changed the query: this time i am looking for a person with name jethin. as there is no cache object the query executes and fetches the result.
-----------------------------------------------------
2017-07-08 19:05:43.646 DEBUG 556 --- [nio-8080-exec-8] o.s.web.servlet.DispatcherServlet        : DispatcherServlet with name 'dispatcherServlet' processing GET request for ## **[/person/find/Jethin]**
2017-07-08 19:05:43.646 DEBUG 556 --- [nio-8080-exec-8] s.w.s.m.m.a.RequestMappingHandlerMapping : Looking up handler method for path /person/find/Jethin
2017-07-08 19:05:43.646 DEBUG 556 --- [nio-8080-exec-8] s.w.s.m.m.a.RequestMappingHandlerMapping : Returning handler method [public java.util.List<com.hemonth.entity.Person> com.hemonth.controller.PersonController.find(java.lang.String)]
2017-07-08 19:05:43.646 DEBUG 556 --- [nio-8080-exec-8] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'personController'
2017-07-08 19:05:43.646 DEBUG 556 --- [nio-8080-exec-8] o.s.web.servlet.DispatcherServlet        : Last-Modified value for [/person/find/Jethin] is: -1
2017-07-08 19:05:43.646 DEBUG 556 --- [nio-8080-exec-8] o.j.s.OpenEntityManagerInViewInterceptor : Opening JPA EntityManager in OpenEntityManagerInViewInterceptor
2017-07-08 19:05:43.648 DEBUG 556 --- [nio-8080-exec-8] o.s.orm.jpa.JpaTransactionManager        : Found thread-bound EntityManager [org.hibernate.jpa.internal.EntityManagerImpl@596631d1] for JPA transaction
2017-07-08 19:05:43.648 DEBUG 556 --- [nio-8080-exec-8] o.s.orm.jpa.JpaTransactionManager        : Creating new transaction with name [com.hemonth.dao.PersonDao.find]: PROPAGATION_REQUIRED,ISOLATION_DEFAULT; ''
2017-07-08 19:05:43.648 DEBUG 556 --- [nio-8080-exec-8] o.s.orm.jpa.JpaTransactionManager        : Exposing JPA transaction as JDBC transaction [org.springframework.orm.jpa.vendor.HibernateJpaDialect$HibernateConnectionHandle@1c64a499]
2017-07-08 19:05:43.649 DEBUG 556 --- [nio-8080-exec-8] o.s.orm.jpa.JpaTransactionManager        : Initiating transaction commit
2017-07-08 19:05:43.650 DEBUG 556 --- [nio-8080-exec-8] o.s.orm.jpa.JpaTransactionManager        : Committing JPA transaction on EntityManager [org.hibernate.jpa.internal.EntityManagerImpl@596631d1]
2017-07-08 19:05:43.650 DEBUG 556 --- [nio-8080-exec-8] o.s.orm.jpa.JpaTransactionManager        : Not closing pre-bound JPA EntityManager after transaction
2017-07-08 19:05:43.651 DEBUG 556 --- [nio-8080-exec-8] m.m.a.RequestResponseBodyMethodProcessor : Written [[com.hemonth.entity.Person@7c4b5bd6]] as "application/json" using [org.springframework.http.converter.json.GsonHttpMessageConverter@af91a64]
2017-07-08 19:05:43.651 DEBUG 556 --- [nio-8080-exec-8] o.s.web.servlet.DispatcherServlet        : Null ModelAndView returned to DispatcherServlet with name 'dispatcherServlet': assuming HandlerAdapter completed request handling
2017-07-08 19:05:43.651 DEBUG 556 --- [nio-8080-exec-8] o.j.s.OpenEntityManagerInViewInterceptor : Closing JPA EntityManager in OpenEntityManagerInViewInterceptor
2017-07-08 19:05:43.651 DEBUG 556 --- [nio-8080-exec-8] o.s.orm.jpa.EntityManagerFactoryUtils    : Closing JPA EntityManager
2017-07-08 19:05:43.652 DEBUG 556 --- [nio-8080-exec-8] o.s.web.servlet.DispatcherServlet        : Successfully completed request
--------------------------------------------------------------------------------------------------------------------------------------------------------------
# now again i do the same query requesting person with name jethin: this time it returns cache object
-------------------------------------------------------
2017-07-08 19:08:07.306 DEBUG 556 --- [nio-8080-exec-6] o.s.web.servlet.DispatcherServlet        : DispatcherServlet with name 'dispatcherServlet' processing GET request for ## **[/person/find/Jethin]**
2017-07-08 19:08:07.306 DEBUG 556 --- [nio-8080-exec-6] s.w.s.m.m.a.RequestMappingHandlerMapping : Looking up handler method for path /person/find/Jethin
2017-07-08 19:08:07.307 DEBUG 556 --- [nio-8080-exec-6] s.w.s.m.m.a.RequestMappingHandlerMapping : Returning handler method [public java.util.List<com.hemonth.entity.Person> com.hemonth.controller.PersonController.find(java.lang.String)]
2017-07-08 19:08:07.307 DEBUG 556 --- [nio-8080-exec-6] o.s.b.f.s.DefaultListableBeanFactory     : Returning cached instance of singleton bean 'personController'
2017-07-08 19:08:07.307 DEBUG 556 --- [nio-8080-exec-6] o.s.web.servlet.DispatcherServlet        : Last-Modified value for [/person/find/Jethin] is: -1
2017-07-08 19:08:07.307 DEBUG 556 --- [nio-8080-exec-6] o.j.s.OpenEntityManagerInViewInterceptor : Opening JPA EntityManager in OpenEntityManagerInViewInterceptor
2017-07-08 19:08:07.310 DEBUG 556 --- [nio-8080-exec-6] m.m.a.RequestResponseBodyMethodProcessor : Written [[com.hemonth.entity.Person@7c4b5bd6]] as "application/json" using [org.springframework.http.converter.json.GsonHttpMessageConverter@af91a64]
2017-07-08 19:08:07.310 DEBUG 556 --- [nio-8080-exec-6] o.s.web.servlet.DispatcherServlet        : Null ModelAndView returned to DispatcherServlet with name 'dispatcherServlet': assuming HandlerAdapter completed request handling
2017-07-08 19:08:07.310 DEBUG 556 --- [nio-8080-exec-6] o.j.s.OpenEntityManagerInViewInterceptor : Closing JPA EntityManager in OpenEntityManagerInViewInterceptor
2017-07-08 19:08:07.311 DEBUG 556 --- [nio-8080-exec-6] o.s.orm.jpa.EntityManagerFactoryUtils    : Closing JPA EntityManager
2017-07-08 19:08:07.311 DEBUG 556 --- [nio-8080-exec-6] o.s.web.servlet.DispatcherServlet        : Successfully completed request
--------------------------------------------------------------------------------------------------------------------------------------------------------------