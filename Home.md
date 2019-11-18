# 学习记录

### 1、ApplicationContextAware
通过实现以上接口，获取ApplicationContext

public class SpringUtil implements ApplicationContextAware {

    private static ApplicationContext applicationContext;

    @Override
    public void setApplicationContext(@NonNull ApplicationContext applicationContext) throws BeansException {
        if (SpringUtil.applicationContext == null) {
            SpringUtil.applicationContext = applicationContext;
        }
    }
}

### 2、@ControllerAdvice
全局controller增强器，可用作全局异常处理
@ControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    /**
     * 捕获手动抛出的异常
     *
     * @param request   request
     * @param response  response
     * @param exception 异常信息
     * @return 返回提示信息
     */
    @ExceptionHandler(ServiceException.class)
    @ResponseBody
    public Object serviceExceptionHandler(HttpServletRequest request, HttpServletResponse response, Exception exception) {
        response.addHeader(X_SERVICE_ERROR_HEADER_NAME, String.valueOf(BIZ_ERROR_CODE));
        return this.processError(request, response, exception);
    }

    /**
     * 处理异常
     *
     * @param request   request
     * @param response  response
     * @param exception 异常信息
     * @return 返回最终结果
     */
    protected Object processError(HttpServletRequest request, HttpServletResponse response, Exception exception) {
        ServiceResultBuilder serviceResultBuilder = ServiceConfig.getInstance().getServiceResultBuilder();
        return serviceResultBuilder.buildError(request, response, exception);
    }
}
### 3、Spring boot 启动之后，执行某些初始化的几种方法

@Configuration
public class SampleWebCommonConfig {
    // 系统启动之后，如果需要初始化的某些东东，几种不同的方法：
 
    // 1
    @PostConstruct
    public void postConstruct(){
        System.out.println("system started, triggered by postConstruct.");
    }
 
    // 5
    @Bean
    public CommandLineRunner initData(){
        return (args) -> {
            System.out.println("system started, triggered by CommandLineRunner.");
            Stream.of(args).forEach(System.out::println);
        };
    }
 
    // 4
    @Bean
    public ApplicationRunner initData2(){
        return (args) -> {
            System.out.println("system started, triggered by ApplicationRunner.");
            Stream.of(args.getSourceArgs()).forEach(System.out::println);
        };
    }
 
    // 3
    @EventListener
    public void onApplicationEvent(ContextRefreshedEvent event) {
        System.out.println("system started, triggered by ContextRefreshedEvent.");
    }
 
    // 2
    @Bean(initMethod = "init")
    public InitMethodBean initMethodBean(){
        return new InitMethodBean();
    }
 
    private static class InitMethodBean{
        void init(){
            System.out.println("system started, triggered by initMethod property.");
        }
    }
}
原文链接：https://blog.csdn.net/ClementAD/article/details/84345196