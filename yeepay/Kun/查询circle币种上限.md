```java
package com.kun.channel.core.front.cicrle;

import com.alibaba.fastjson.JSON;
import com.alibaba.fastjson.JSONArray;
import com.alibaba.fastjson.JSONObject;
import com.kun.common.util.AesUtil;
import org.junit.Test;

import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;

/**
 * 直连 Circle CPN list routes，打印支持的支付路由。
 * API: GET https://api.circle.com/v1/cpn/configurations/routes
 * 文档: https://developers.circle.com/api-reference/cpn/cpn-platform/list-routes
 *
 * sourceCurrency、destinationCountry 必填。其余过滤项留空则不传，接口返回该条件下全部可用值。
 */
public class CircleListRoutesIntegrationTest {

    private static final String BASE_URL = "https://api.circle.com";
    private static final String ROUTES_PATH = "/v1/cpn/configurations/routes";
    /**
     * 与 bootstrap-local.yml 中 CIRCLE.api_key 一致，AesUtil 解密后作为 Bearer Token。
     */
    private static final String API_KEY_ENCRYPTED =
            "6bad507dc600f7d5159f2eb9b0aa089d157e190f1c985580fcb24dcb4aba5d4b5b25da6677171d8cc96b7d5cbb2781f40f99cdd7095f3caaa1b51d716ef3a16f373bb66de21c00862661d7feee467dcb";

    /** 源币种，必填：USDC / EURC */
    private static final String SOURCE_CURRENCY = "USDC";
    /** 目标国家，必填：ISO 3166-1 alpha-2，例如 HK、MX */
    private static final String DESTINATION_COUNTRY = "HK";
    /** 可选：目标法币，例如 HKD、MXN */
    private static final String DESTINATION_CURRENCY = "";
    /** 可选：支付方式，例如 FPS、CHATS、SPEI、WIRE */
    private static final String PAYMENT_METHOD_TYPE = "";
    /** 可选：区块链，例如 ETH、MATIC、SOL */
    private static final String BLOCKCHAIN = "";
    /** 可选：场景，例如 B2B、B2C、C2C、C2B */
    private static final String USE_CASE = "";
    /** 可选：交易版本，VERSION_1 / VERSION_2，不传默认 VERSION_1 */
    private static final String TRANSACTION_VERSION = "";

    /**
     * 按本地下发路径表拉取单笔限额。sourceCurrency 固定 USDC。
     * 默认只查 ETH；把 PAYOUT_RAIL_BLOCKCHAIN 留空则不传 blockchain，查询全部链。
     */
    @Test
    public void listPayoutRailAmountLimits() throws Exception {
        String apiKey = AesUtil.decrypt(API_KEY_ENCRYPTED);
        // 默认 ETH；留空则不传 blockchain，查询全部链
        String blockchain = "ETH-SEPOLIA";
        String[][] rails = new String[][]{
                {"PH", "PHP", "INSTAPAY"},
                {"PH", "PHP", "PESONET"},
                {"SG", "SGD", "BANK-TRANSFER"},
                {"US", "USD", "FEDWIRE"},
                {"HK", "USD", "CHATS"},
                {"HK", "HKD", "CHATS"},
                {"AE", "AED", "BANK-TRANSFER"},
                {"VN", "VND", "BANK-TRANSFER"},
                {"NG", "NGN", "BANK-TRANSFER"},
                {"AL", "EUR", "SEPA"},
                {"AD", "EUR", "SEPA"},
                {"CY", "EUR", "SEPA"},
                {"CZ", "EUR", "SEPA"},
                {"GR", "EUR", "SEPA"},
                {"IS", "EUR", "SEPA"},
                {"LI", "EUR", "SEPA"},
                {"LU", "EUR", "SEPA"},
                {"MT", "EUR", "SEPA"},
                {"MD", "EUR", "SEPA"},
                {"MC", "EUR", "SEPA"},
                {"ME", "EUR", "SEPA"},
                {"MK", "EUR", "SEPA"},
                {"SM", "EUR", "SEPA"},
                {"SK", "EUR", "SEPA"},
                {"SI", "EUR", "SEPA"},
                {"CH", "EUR", "SEPA"},
                {"GB", "EUR", "SEPA"},
                {"VA", "EUR", "SEPA"}
        };
        String[] versions = new String[]{"", "VERSION_2"};
        System.out.println("国家 | 币种 | 支付方式 | 版本 | 区块链 | 场景 | 法币下限 | 法币上限 | USDC下限 | USDC上限");
        for (String[] rail : rails) {
            String country = rail[0];
            String currency = rail[1];
            String method = rail[2];
            boolean any = false;
            for (String version : versions) {
                String requestUrl = BASE_URL + ROUTES_PATH
                        + "?sourceCurrency=" + SOURCE_CURRENCY
                        + "&destinationCountry=" + country
                        + "&destinationCurrency=" + currency
                        + "&paymentMethodType=" + method
                        + (blockchain.isEmpty() ? "" : "&blockchain=" + blockchain)
                        + (version.isEmpty() ? "" : "&transactionVersion=" + version);
                String body = httpGet(requestUrl, apiKey);
                JSONObject responseJson = parseJson(body);
                if (responseJson == null) {
                    System.out.println(country + " | " + currency + " | " + method + " | " + versionLabel(version)
                            + " | 响应不是 JSON: " + body);
                    continue;
                }
                if (responseJson.getInteger("code") != null && responseJson.getInteger("code") != 0) {
                    System.out.println(country + " | " + currency + " | " + method + " | " + versionLabel(version)
                            + " | 错误 " + responseJson.getInteger("code") + " " + responseJson.getString("message"));
                    continue;
                }
                JSONArray routes = responseJson.getJSONArray("data");
                if (routes == null || routes.isEmpty()) {
                    System.out.println(country + " | " + currency + " | " + method + " | " + versionLabel(version) + " | 无路由");
                    continue;
                }
                any = true;
                for (int i = 0; i < routes.size(); i++) {
                    JSONObject route = routes.getJSONObject(i);
                    JSONObject fiat = route.getJSONObject("fiatLimit");
                    JSONObject crypto = route.getJSONObject("cryptoLimit");
                    System.out.println(country + " | " + currency + " | " + method + " | " + versionLabel(version)
                            + " | " + route.getString("blockchain")
                            + " | " + route.getJSONArray("useCases")
                            + " | " + limitValue(fiat, "min")
                            + " | " + limitValue(fiat, "max")
                            + " | " + limitValue(crypto, "min")
                            + " | " + limitValue(crypto, "max"));
                }
            }
            if (!any) {
                System.out.println(country + " | " + currency + " | " + method + " | 两个版本都没有路由");
            }
        }
    }

    private JSONObject parseJson(String body) {
        if (body == null) {
            return null;
        }
        String text = body.trim();
        if (text.isEmpty() || text.charAt(0) != '{') {
            return null;
        }
        try {
            return JSONObject.parseObject(text);
        } catch (Exception e) {
            return null;
        }
    }

    private String versionLabel(String version) {
        return version.isEmpty() ? "VERSION_1" : version;
    }

    private String limitValue(JSONObject limit, String field) {
        if (limit == null || limit.get(field) == null) {
            return "-";
        }
        return String.valueOf(limit.get(field));
    }

    @Test
    public void listSupportedPaymentRoutes() throws Exception {
        String apiKey = AesUtil.decrypt(API_KEY_ENCRYPTED);
        String requestUrl = buildRequestUrl();
        System.out.println("请求 URL: " + requestUrl);

        String responseBody = httpGet(requestUrl, apiKey);
        System.out.println("原始响应: " + responseBody);

        JSONObject responseJson = parseJson(responseBody);
        if (responseJson == null) {
            System.out.println("响应不是 JSON，无法解析路由列表");
            return;
        }
        if (responseJson == null) {
            System.out.println("响应为空");
            return;
        }
        System.out.println(JSON.toJSONString(responseJson, true));

        if (responseJson.containsKey("code") && responseJson.getInteger("code") != null
                && responseJson.getInteger("code") != 0) {
            System.out.println("Circle API 返回错误: code=" + responseJson.getInteger("code")
                    + ", message=" + responseJson.getString("message"));
            return;
        }

        JSONArray routes = responseJson.getJSONArray("data");
        if (routes == null || routes.isEmpty()) {
            System.out.println("未返回任何路由数据");
            return;
        }
        printRoutes(routes);
    }

    private String buildRequestUrl() throws Exception {
        StringBuilder url = new StringBuilder(BASE_URL).append(ROUTES_PATH).append("?");
        appendQuery(url, "sourceCurrency", SOURCE_CURRENCY, true);
        appendQuery(url, "destinationCountry", DESTINATION_COUNTRY, true);
        appendQuery(url, "destinationCurrency", DESTINATION_CURRENCY, false);
        appendQuery(url, "paymentMethodType", PAYMENT_METHOD_TYPE, false);
        appendQuery(url, "blockchain", BLOCKCHAIN, false);
        appendQuery(url, "useCase", USE_CASE, false);
        appendQuery(url, "transactionVersion", TRANSACTION_VERSION, false);
        return url.toString();
    }

    private void appendQuery(StringBuilder url, String name, String value, boolean required) throws Exception {
        if (value == null || value.trim().isEmpty()) {
            if (required) {
                throw new IllegalArgumentException(name + " 不能为空");
            }
            return;
        }
        if (url.charAt(url.length() - 1) != '?') {
            url.append('&');
        }
        url.append(name).append('=').append(URLEncoder.encode(value.trim(), "UTF-8"));
    }

    private String httpGet(String requestUrl, String apiKey) throws Exception {
        HttpURLConnection connection = (HttpURLConnection) new URL(requestUrl).openConnection();
        connection.setRequestMethod("GET");
        connection.setConnectTimeout(30000);
        connection.setReadTimeout(30000);
        connection.setRequestProperty("Content-Type", "application/json");
        connection.setRequestProperty("Authorization", "Bearer " + apiKey);
        connection.setRequestProperty("Accept", "application/json");
        connection.setRequestProperty("User-Agent", "Mozilla/5.0");
        connection.setRequestProperty("Accept-Language", "en-US,en;q=0.9");

        int status = connection.getResponseCode();
        System.out.println("HTTP Status: " + status);

        InputStream stream = status >= 400 ? connection.getErrorStream() : connection.getInputStream();
        if (stream == null) {
            return "";
        }
        return readResponse(stream);
    }

    private String readResponse(InputStream stream) throws IOException {
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        byte[] buffer = new byte[4096];
        int len;
        while ((len = stream.read(buffer)) != -1) {
            baos.write(buffer, 0, len);
        }
        return new String(baos.toByteArray(), StandardCharsets.UTF_8);
    }

    private void printRoutes(JSONArray routes) {
        System.out.println("========== Circle 支持的支付路由，共 " + routes.size() + " 条 ==========");
        System.out.printf("%-8s | %-16s | %-14s | %-22s | %-22s | %s%n",
                "目标币", "支付方式", "区块链", "加密限额", "法币限额", "使用场景");
        System.out.println("--------------------------------------------------------------------------------------------------------------");
        for (int i = 0; i < routes.size(); i++) {
            JSONObject route = routes.getJSONObject(i);
            if (route == null) {
                continue;
            }
            System.out.printf("%-8s | %-16s | %-14s | %-22s | %-22s | %s%n",
                    route.getString("destinationCurrency"),
                    route.getString("paymentMethodType"),
                    route.getString("blockchain"),
                    formatLimit(route.getJSONObject("cryptoLimit")),
                    formatLimit(route.getJSONObject("fiatLimit")),
                    route.getJSONArray("useCases"));
        }
    }

    private String formatLimit(JSONObject limit) {
        if (limit == null) {
            return "-";
        }
        return limit.getString("currency") + " [" + limit.get("min") + ", " + limit.get("max") + "]";
    }
}
```