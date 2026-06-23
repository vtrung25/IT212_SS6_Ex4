# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

## 1. Nội dung Prompt học tập kiến thức kỹ thuật nâng cao do bạn thiết kế

Dưới đây là prompt tối ưu áp dụng bộ kỹ năng viết Prompt học kiến thức kỹ thuật (bao gồm giải thích đa cấp độ, so sánh đối chiếu sâu, cung cấp ví dụ thực tế và giải quyết kịch bản lỗi):

```text
[ROLE & CONTEXT]
Bạn là một Technical Lead kiêm Giảng viên Khoa học Máy tính có khả năng truyền tải các khái niệm kỹ thuật phức tạp một cách dễ hiểu. Tôi là một Java Developer muốn học về lập trình bất đồng bộ (Asynchronous) và không nghẽn (Non-blocking) trong Spring Boot bằng WebClient.

[TASK & OBJECTIVE]
Hãy giải thích nguyên lý hoạt động của WebClient, so sánh nó với RestTemplate truyền thống và cung cấp một mẫu code Spring Boot kết nối API vận chuyển bên thứ ba hoàn chỉnh.

[INSTRUCTIONS & SKILLS APPLIED]
Hãy trả lời thông qua 3 phần sau, áp dụng các kỹ năng học tập kỹ thuật:

Phần 1: Giải thích đa cấp độ (Level-based Explanation)
- Cấp độ 1 (Dành cho người mới bắt đầu): Giải thích cơ chế "Bất đồng bộ (Asynchronous)" và "Không nghẽn (Non-blocking)" của WebClient bằng cách sử dụng một phép ẩn dụ thực tế trong đời sống (ví dụ: cách đặt món ăn tại nhà hàng hoặc cách phục vụ tại quán cafe). Tránh dùng các từ chuyên ngành phức tạp.
- Cấp độ 2 (Dành cho Senior Developer): Giải thích sâu hơn bằng các khái niệm kỹ thuật cốt lõi bao gồm Event Loop, Reactive Streams, Non-blocking Socket I/O, và sự khác biệt giữa các đối tượng Mono và Flux.

Phần 2: Bảng so sánh đối chiếu sâu (Comparative Analysis)
- Hãy lập bảng so sánh chi tiết giữa RestTemplate (Blocking) và WebClient (Non-blocking) đối với các tiêu chí:
  1. Mô hình xử lý luồng (Threading Model).
  2. Mức tiêu thụ tài nguyên hệ thống (Thread, RAM) khi chịu tải lớn.
  3. Số lượng kết nối tối đa ước tính và cách hệ thống phản ứng khi xử lý 10,000 yêu cầu đồng thời (Concurrency).
  4. Sự hỗ trợ cho Reactive Programming.

Phần 3: Mã nguồn thực tế hoàn chỉnh (Practical Example with Resilience)
- Viết class Java Spring Boot `DeliveryIntegrationService` sử dụng WebClient để gửi thông tin đơn hàng sang API của bên thứ ba bằng phương thức POST.
- Ràng buộc kỹ thuật của đoạn code:
  1. Cấu hình Connection Timeout là 5 giây.
  2. Cấu hình Read/Write Timeout là 5 giây sử dụng Netty HttpClient.
  3. Cấu hình cơ chế tự động Retry 3 lần (với độ trễ tăng dần - Exponential Backoff hoặc trễ cố định) nếu gặp lỗi sập mạng (Network error) hoặc Timeout, trước khi ném ra ngoại lệ và ghi log bằng @Slf4j.
  4. Trả về kết quả bất đồng bộ `Mono<String>` đại diện cho ID giao vận từ đối tác.

[OUTPUT FORMAT]
- Trình bày rõ ràng 3 phần theo tiêu đề đã yêu cầu.
- Code Java phải sạch, sử dụng chú thích chi tiết cho từng cấu hình WebClient.
```

---

## 2. Minh chứng chạy thực tế (Text log phản hồi của AI)

Dưới đây là toàn bộ phản hồi từ AI khi nhận được prompt học tập kỹ thuật ở trên:

***

### PHẢN HỒI CỦA AI:

Chào bạn, tôi xin trình bày chi tiết về cơ chế hoạt động bất đồng bộ của WebClient, bảng so sánh hiệu năng và mã nguồn Java Spring Boot cấu hình an toàn cho nghiệp vụ đồng bộ vận chuyển.

---

### Phần 1: Giải thích đa cấp độ (Level-based Explanation)

#### Cấp độ 1: Dành cho người mới bắt đầu (Ẩn dụ "Quán Cafe")

Hãy tưởng tượng bạn bước vào hai quán cafe khác nhau có cách phục vụ khác nhau:

*   **Quán Cafe Blocking (RestTemplate):** 
    Khi bạn gọi món tại quầy, nhân viên thu ngân ghi đơn của bạn và đứng im tại chỗ chờ nhân viên pha chế làm xong ly cafe. Trong suốt 5 phút đó, nhân viên thu ngân này không tiếp nhận thêm bất kỳ khách hàng nào khác. Các khách hàng phía sau phải xếp hàng dài chờ đợi. Nếu có 100 khách hàng mua cafe đồng thời, quán buộc phải thuê 100 nhân viên thu ngân đứng xếp hàng, dẫn tới chi phí nhân sự cực lớn, nhưng hầu hết thời gian họ chỉ đứng im chờ đợi.
*   **Quán Cafe Non-blocking (WebClient):** 
    Bạn gọi món tại quầy. Nhân viên thu ngân nhận đơn của bạn, đưa cho bạn một **thiết bị báo rung (tương đương với Mono/Flux)** và nói: "Khi nào nước xong thiết bị sẽ rung, mời anh/chị ra ghế ngồi chờ". Ngay sau đó, nhân viên thu ngân tiếp tục nhận đơn của khách hàng thứ 2, thứ 3... Chỉ cần duy nhất 1 nhân viên thu ngân (1 Thread), quán vẫn phục vụ hàng trăm khách hàng mà không ai bị nghẽn ở quầy. Khi ly cafe của bạn làm xong, thiết bị báo rung báo hiệu cho bạn đến lấy (đây là cơ chế Callback/Subscribe).

---

#### Cấp độ 2: Dành cho Senior Developer (Kiến trúc Reactive)

WebClient hoạt động dựa trên thư viện **Project Reactor** và chạy trên nền tảng máy chủ web Netty, áp dụng mô hình **Event Loop** tương tự như Node.js:

*   **Event Loop:** Thay vì cấp phát một Thread cho mỗi request (Thread-per-request model), Netty sử dụng một số lượng rất nhỏ Thread (thường bằng số core CPU) gọi là Event Loop Threads. Mọi yêu cầu I/O (gọi API, truy vấn DB) được đăng ký dưới dạng một Event. Event Loop liên tục quét và chuyển giao các yêu cầu I/O này cho Kernel hệ điều hành xử lý (thông qua cơ chế non-blocking socket như epoll/kqueue). Khi hệ điều hành hoàn tất việc đọc/ghi dữ liệu, nó sẽ thông báo lại và Event Loop sẽ kích hoạt callback để xử lý tiếp dữ liệu trả về.
*   **Mono & Flux (Reactive Streams):**
    *   **Mono<T>:** Đại diện cho một luồng dữ liệu bất đồng bộ chứa **0 hoặc 1** phần tử (phù hợp với các lời gọi API RESTful thông thường trả về 1 Object hoặc lỗi).
    *   **Flux<T>:** Đại diện cho một luồng dữ liệu bất đồng bộ chứa **từ 0 đến N** phần tử (phù hợp khi nhận luồng dữ liệu liên tục - Streaming - hoặc Server-Sent Events).
    *   Cả Mono và Flux đều là các "Publisher" (nhà xuất bản). Dữ liệu sẽ không được thực thi hay truyền đi cho đến khi có một "Subscriber" đăng ký lắng nghe (thông qua lệnh `.subscribe()` hoặc tích hợp luồng Spring WebFlux).

---

### Phần 2: Bảng so sánh đối chiếu sâu (Comparative Analysis)

| Tiêu chí | RestTemplate (Blocking) | WebClient (Non-blocking) |
| :--- | :--- | :--- |
| **Mô hình xử lý luồng (Threading Model)** | **Thread-per-request:** Mỗi yêu cầu HTTP chiếm dụng hoàn toàn 1 Thread từ đầu đến khi nhận được response. | **Event Loop:** Một lượng nhỏ Thread (Event Loops) xử lý hàng ngàn request đồng thời bằng cách đăng ký event I/O. |
| **Mức tiêu thụ tài nguyên (Thread, RAM)** | **Rất cao:** Mỗi thread tiêu tốn khoảng 1MB RAM cho call stack. Khi chịu tải lớn, lượng RAM phình to nhanh chóng để duy trì các thread nhàn rỗi (idle threads) đang đợi I/O. | **Cực kỳ thấp:** Số lượng thread cố định giúp giảm tải chuyển ngữ cảnh (context switching). Tài nguyên RAM được tối ưu hóa tối đa. |
| **Khi xử lý 10,000 yêu cầu đồng thời** | Hệ thống sẽ nhanh chóng rơi vào trạng thái nghẽn cổ chai (Out of Memory hoặc Thread Exhaustion) vì Tomcat mặc định chỉ có 200 threads. | Hệ thống hoạt động mượt mà. 10,000 kết nối đồng thời được giữ mở dưới dạng các Non-blocking Sockets trên hệ điều hành và xử lý tuần tự bởi Event Loop. |
| **Hỗ trợ Reactive Programming** | Không hỗ trợ (Chỉ trả về Object đồng bộ). | Hỗ trợ hoàn hảo (Tích hợp sâu với Project Reactor, Mono, Flux, WebFlux). |

---

### Phần 3: Mã nguồn thực tế lớp `DeliveryIntegrationService`

Dưới đây là mã nguồn Spring Boot cấu hình WebClient sử dụng Netty để kiểm soát Timeout và tự động Retry với cơ chế tăng dần thời gian chờ (Exponential Backoff):

#### File: `DeliveryConfig.java` (Cấu hình WebClient)
```java
package com.speedycart.config;

import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;
import io.netty.handler.timeout.WriteTimeoutHandler;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.netty.http.client.HttpClient;

import java.time.Duration;
import java.util.concurrent.TimeUnit;

@Configuration
public class WebClientConfig {

    @Bean
    public WebClient deliveryWebClient() {
        // 1. Cấu hình Netty HttpClient với các chỉ số Timeout
        HttpClient httpClient = HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000) // Connection Timeout: 5 giây
                .responseTimeout(Duration.ofSeconds(5))            // Response Timeout: 5 giây
                .doOnConnected(conn -> conn
                        .addHandlerLast(new ReadTimeoutHandler(5, TimeUnit.SECONDS))  // Read Timeout: 5 giây
                        .addHandlerLast(new WriteTimeoutHandler(5, TimeUnit.SECONDS))); // Write Timeout: 5 giây

        // 2. Build WebClient sử dụng Connector của Netty
        return WebClient.builder()
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .baseUrl("https://api.speedydelivery.vn") // URL API đối tác vận chuyển
                .defaultHeader("Content-Type", "application/json")
                .defaultHeader("Authorization", "Bearer TOKEN_PARTNER_SECRET")
                .build();
    }
}
```

#### File: `DeliveryIntegrationService.java`
```java
package com.speedycart.service;

import com.speedycart.model.Order;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;
import reactor.util.retry.Retry;

import java.time.Duration;

@Slf4j
@Service
@RequiredArgsConstructor
public class DeliveryIntegrationService {

    private final WebClient deliveryWebClient;

    /**
     * Gửi yêu cầu vận chuyển bất đồng bộ sang bên thứ ba.
     * @param order Đối tượng đơn hàng cần đồng bộ.
     * @return Mono<String> chứa mã vận đơn (deliveryTrackingId) nhận về từ đối tác.
     */
    public Mono<String> syncOrderToDeliveryPartner(Order order) {
        log.info("Bắt đầu đồng bộ đơn hàng sang hệ thống vận chuyển. Order ID: {}", order.getId());

        // Đối tượng request gửi sang đối tác
        DeliveryRequest request = new DeliveryRequest(
                order.getId(),
                order.getCustomerId(),
                order.getShippingDistanceKm()
        );

        return deliveryWebClient.post()
                .uri("/v1/deliveries/create")
                .bodyValue(request)
                .retrieve()
                // Chuyển đổi response body sang đối tượng Response
                .bodyToMono(DeliveryResponse.class)
                // Lấy ra mã vận đơn từ response
                .map(DeliveryResponse::getTrackingId)
                // Cấu hình cơ chế tự động Retry 3 lần
                .retryWhen(Retry.backoff(3, Duration.ofSeconds(2)) // Retry 3 lần, lần đầu sau 2s, tăng dần (exponential)
                        .filter(throwable -> isTransientError(throwable)) // Chỉ retry nếu gặp lỗi mạng hoặc timeout
                        .doBeforeRetry(retrySignal -> log.warn(
                                "Đồng bộ đơn hàng {} thất bại. Đang thử lại lần {}... Lỗi: {}", 
                                order.getId(), 
                                retrySignal.totalRetries() + 1, 
                                retrySignal.failure().getMessage()
                        ))
                )
                // Xử lý khi tất cả các lần thử lại đều thất bại
                .doOnError(error -> log.error(
                        "Đã thử lại 3 lần nhưng không thể đồng bộ đơn hàng {} sang đối tác vận chuyển. Lỗi: {}", 
                        order.getId(), 
                        error.getMessage()
                ))
                // Trả về luồng xử lý hoặc fallback nếu lỗi
                .onErrorResume(error -> Mono.error(
                        new RuntimeException("Lỗi đồng bộ vận chuyển sau 3 lần retry: " + error.getMessage())
                ));
    }

    /**
     * Xác định xem lỗi có thể tự phục hồi (transient error) để tiến hành Retry hay không.
     */
    private boolean isTransientError(Throwable throwable) {
        // Retry nếu có lỗi kết nối mạng (ConnectTimeout, ReadTimeout...)
        return throwable instanceof java.net.ConnectException 
                || throwable instanceof io.netty.channel.ConnectTimeoutException
                || throwable instanceof io.netty.handler.timeout.ReadTimeoutException
                || throwable instanceof io.netty.handler.timeout.WriteTimeoutException;
    }

    // Các class DTO nội bộ phục vụ API
    private static class DeliveryRequest {
        public String orderId;
        public String customerId;
        public double distance;

        public DeliveryRequest(String orderId, String customerId, double distance) {
            this.orderId = orderId;
            this.customerId = customerId;
            this.distance = distance;
        }
    }

    private static class DeliveryResponse {
        private String trackingId;

        public String getTrackingId() {
            return trackingId;
        }

        public void setTrackingId(String trackingId) {
            this.trackingId = trackingId;
        }
    }
}
```

***
*(Kết thúc phản hồi từ AI)*
