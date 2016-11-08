# Reading multiple resources from a jar-file

Do not use File. Use getResourceAsInputStream or use Spring Boot's **PathMatchingResourcePatternResolver**

    PathMatchingResourcePatternResolver resolver = new PathMatchingResourcePatternResolver();	

    Resource[] resources = resolver.getResources("classpath*:validation-rules/**/*.rq");

    for (Resource r : resources) {
        logger.info("validation-file: " + r.toString());
        InputStream is = r.getInputStream();

        String content = IOUtils.toString(is, "UTF-8");  
        is.close();
    }
