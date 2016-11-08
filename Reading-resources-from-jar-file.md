# Reading resources from a jar-file

Do not use File. Use Spring Boot's 

    PathMatchingResourcePatternResolver resolver = new PathMatchingResourcePatternResolver();
		
    Resource[] resources = resolver.getResources("classpath*:validation-rules/**/*.rq");
