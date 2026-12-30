# shiro  url有中文导致的400 Bad Request

## 问题产生

在某个项目中，因为将shiro-spring 从1.6升级到1.12.0，在前端请求后，出现了`400 Bad Reqest`,排查发现是某个傻逼的人将中文当url的path参数

```text
http://localhost:7772/web/index/getThematic/%E6%A3%AE%E6%9E%97%E7%97%85%E8%99%AB%E5%AE%B3
```

上面请求400 

```text
http://localhost:7772/web/index/getThematic/1
```

上述请求正常

## 问题排查

### 尝试1

在google查询`springboot2.7url中文400`,发现大部分的答案都指向内置的tomcat 的uri 编码问题，尝试在配置文件增加

```properties
server.tomcat.uri-encoding=utf8
```

并没有解决，垃圾csdn（https://blog.csdn.net/baojyy1/article/details/131103761）

### 尝试2

google第一个结果还有一个jeecg-boot的一个issue [2,4版本问题如果url中有包括中文（已编码），就报400 Bad Request](https://github.com/jeecgboot/jeecg-boot/issues/2069)

问题指向shiro的版本问题

![image-20231130102830768](E:\csc\work-daily\shiro url有中文导致请求400.assets\image-20231130102830768.png)

尝试将shiro的版本降低到1.6，中文url可正常访问，但是shiro1.6已经报了多个cve问题，不能单纯降版本

### 尝试3

确定了shiro的问题，参考了[SpringBoot解决中文url请求报400的问题](https://blog.csdn.net/baojyy1/article/details/131103761) 和 [InvalidRequestFilter](https://blog.pressed.top/2021/03/26/springboot_shiro/#InvalidRequestFilter)的描述：

这是一个Shiro在springboot中默认配置的**全局过滤器**，作用是**拦截过滤非法字符的Url**，由于地方原因，这个过滤器会直接把中文字符是为非法，从而拦截请求，返回错误代码`400`。然而这种情况并不会影响有中文的`QueryParameter`请求，因为在过滤阶段，Shiro InvalidRequestFilter 将验证三种URL，其中我们可以从浏览器看到的Url中文会经过`Url编码`因此不会受到过滤器影响，而第二种则是来自Tomcat内部的`ServerUrl`这个表示除去`QueryParameter`的部分，且没有进行`UrlDecode`，**对于普通的Get请求不存在中文映射则放行，而对于RESTFul风格的请求，如果有中文则会被拦截！**

#### [○](https://blog.pressed.top/2021/03/26/springboot_shiro/#防止中文Restful请求被拦截)防止中文Restful请求被拦截

从源码分析得出，只要替换掉`InvalidRequestFilter`则可以解决该问题。

为了最大程度保留`InvalidRequestFilter`替我们实现好的的功能，我们直接复制一份源码修改其中用于判断字符的关键代码，然后配置到`ShiroFilterFactoryBean`中的`globalFilter`即可。

参考代码: `CNInvalidRequestFilter`

```java
import org.apache.shiro.util.StringUtils;
import org.apache.shiro.web.filter.AccessControlFilter;
import org.apache.shiro.web.util.WebUtils;

import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;
import javax.servlet.http.HttpServletRequest;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import java.util.Objects;
import java.util.stream.Stream;

/**
 * @author csc
 * @version V1.0
 * @ClassName CNInvalidRequestFilter
 * @Description shiro1.6后的中文字符过滤器，防止url上有中文出现400的问题，参考https://blog.pressed.top/2021/03/26/springboot_shiro/#InvalidRequestFilter
 * @Date 2023/11/30 0001 10:16
 */
public class CNInvalidRequestFilter extends AccessControlFilter {
    private static final List<String> SEMICOLON = Collections.unmodifiableList(Arrays.asList(";", "%3b", "%3B"));
    private static final List<String> BACKSLASH = Collections.unmodifiableList(Arrays.asList("\\", "%5c", "%5C"));
    private boolean blockSemicolon = true;
    private boolean blockBackslash = !Boolean.getBoolean("org.apache.shiro.web.ALLOW_BACKSLASH");
    private boolean blockNonAscii = true;
    
    protected boolean isAccessAllowed(ServletRequest req, ServletResponse response, Object mappedValue) throws Exception {
        HttpServletRequest request = WebUtils.toHttp(req);
        return this.isValid(request.getRequestURI()) && this.isValid(request.getServletPath()) && this.isValid(request.getPathInfo());
    }
    
    private boolean isValid(String uri) {
        return !StringUtils.hasText(uri) || !this.containsSemicolon(uri) && !this.containsBackslash(uri) && !this.containsNonAsciiCharacters(uri);
    }
    
    protected boolean onAccessDenied(ServletRequest request, ServletResponse response) throws Exception {
        WebUtils.toHttp(response).sendError(400, "Invalid request");
        return false;
    }
    
    private boolean containsSemicolon(String uri) {
        if (this.isBlockSemicolon()) {
            Stream<String> var10000 = SEMICOLON.stream();
            Objects.requireNonNull(uri);
            return var10000.anyMatch(uri::contains);
        } else {
            return false;
        }
    }
    
    private boolean containsBackslash(String uri) {
        if (this.isBlockBackslash()) {
            Stream<String> var10000 = BACKSLASH.stream();
            Objects.requireNonNull(uri);
            return var10000.anyMatch(uri::contains);
        } else {
            return false;
        }
    }
    
    private boolean containsNonAsciiCharacters(String uri) {
        if (this.isBlockNonAscii()) {
            return !containsOnlyPrintableAsciiCharacters(uri);
        } else {
            return false;
        }
    }
    
    private boolean isChinese(char c) {
        Character.UnicodeBlock ub = Character.UnicodeBlock.of(c);
        return ub == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS
                || ub == Character.UnicodeBlock.CJK_COMPATIBILITY_IDEOGRAPHS
                || ub == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS_EXTENSION_A
                || ub == Character.UnicodeBlock.CJK_UNIFIED_IDEOGRAPHS_EXTENSION_B
                || ub == Character.UnicodeBlock.CJK_SYMBOLS_AND_PUNCTUATION
                || ub == Character.UnicodeBlock.HALFWIDTH_AND_FULLWIDTH_FORMS
                || ub == Character.UnicodeBlock.GENERAL_PUNCTUATION;
    }
    
    private boolean containsOnlyPrintableAsciiCharacters(String uri) {
        int length = uri.length();
        
        for(int i = 0; i < length; ++i) {
            char c = uri.charAt(i);
            if ((c < ' ' || c > '~') && !isChinese(c)) {
                return false;
            }
        }
        
        return true;
    }
    
    public boolean isBlockSemicolon() {
        return this.blockSemicolon;
    }
    
    public void setBlockSemicolon(boolean blockSemicolon) {
        this.blockSemicolon = blockSemicolon;
    }
    
    public boolean isBlockBackslash() {
        return this.blockBackslash;
    }
    
    public void setBlockBackslash(boolean blockBackslash) {
        this.blockBackslash = blockBackslash;
    }
    
    public boolean isBlockNonAscii() {
        return this.blockNonAscii;
    }
    
    public void setBlockNonAscii(boolean blockNonAscii) {
        this.blockNonAscii = blockNonAscii;
    }
}

```

SecurityConfig配置文件

```javav
    @Bean
    public ShiroFilterFactoryBean shiroFilterFactory(DefaultWebSecurityManager securityManager) {
        ShiroFilterFactoryBean factoryBean = new ShiroFilterFactoryBean();
        factoryBean.setSecurityManager(securityManager);
        // 装载 Filters
        Map<String, Filter> filterMap = new HashMap<>();
        //设置我们自定义的url中文过滤器
        filterMap.put("invalid", new CNInvalidRequestFilter());
        
        filterMap.put("restFilter", new RestFilter());
        factoryBean.setFilters(filterMap);
        //必须设置此globalFilter，参考文档https://blog.pressed.top/2021/03/26/springboot_shiro/#InvalidRequestFilter
        List<String> globalFilters = new ArrayList<>();
        globalFilters.add("invalid");
        factoryBean.setGlobalFilters(globalFilters);
        // 权限拦截 URL
        Map<String, String> filterRuleMap = new LinkedHashMap<>();

        filterRuleMap.put("/security-fallback/**", "anon");
        filterRuleMap.put("/app/**", "anon");
        if (filterRules != null) {
            for (String rule : filterRules) {
                String[] parts = rule.split("\\s*:\\s*");
                filterRuleMap.put(parts[0], parts[1]);
            }
        }

        factoryBean.setFilterChainDefinitionMap(filterRuleMap);

        return factoryBean;
    }
```

主要是在`ShiroFilterFactoryBean`中配置中文过滤filter和全局filter

问题解决