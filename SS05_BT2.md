# BÀI 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs và Phân tích Giả định)

## 1. Nội dung Prompt sau khi tối ưu

Dưới đây là prompt đã được tối ưu hóa toàn diện bằng cách tích hợp cả 3 kỹ thuật: **Multiple Options** (Đa dạng phương án), **Trade-offs** (So sánh ưu/nhược điểm trực quan), và **Phân tích giả định (What-if Scenarios)**.

```text
Hãy đóng vai trò là một System Architect kiêm Senior Java Developer chuyên nghiệp. 

Bối cảnh: Tôi đang thiết kế một dịch vụ thông báo (Notification Service) trong hệ thống Spring Boot để gửi email và SMS quảng bá cho khoảng 1 triệu người dùng cùng lúc. Nếu gửi đồng bộ (Synchronous), API sẽ bị nghẽn (Timeout). Tôi cần xây dựng giải pháp xử lý bất đồng bộ (Asynchronous) chịu tải cao và bền vững.

Nhiệm vụ của bạn:
1. Đề xuất ít nhất 3 phương án kiến trúc (Multiple Options) để xử lý bất đồng bộ tác vụ gửi tin nhắn trong Spring Boot (ví dụ: dùng @Async của Spring, dùng Message Queue như RabbitMQ/ActiveMQ, hoặc dùng Apache Kafka, v.v.).

2. Lập bảng so sánh chi tiết ưu/nhược điểm (Trade-offs) của 3 phương án trên dựa trên các tiêu chí: Độ phức tạp cài đặt, Độ tin cậy (khả năng mất tin), Khả năng mở rộng (Scalability), Quản lý tải (Backpressure), và Chi phí vận hành.

3. Phân tích rủi ro bằng cách đưa ra giải pháp xử lý cho các kịch bản giả định (What-if Scenarios) sau:
   - Kịch bản A: API của đối tác bên thứ ba (SMS/Email Gateway) đột ngột phản hồi chậm (từ 500ms vọt lên 10s) hoặc bị sập hoàn toàn.
   - Kịch bản B: Server Spring Boot chứa luồng xử lý bị sập (Crash) đột ngột hoặc restart giữa chừng khi đang chạy dở chiến dịch.
   - Kịch bản C: Hệ thống kích hoạt đồng thời 1 triệu thông báo trong thời gian cực ngắn.

4. Dựa trên phân tích trên, hãy đề xuất giải pháp tối ưu nhất cho quy mô 1 triệu người dùng và cung cấp mã nguồn Java 17 minh họa cấu hình + code xử lý cơ bản (Producer/Consumer) cho giải pháp được chọn, đảm bảo tích hợp cơ chế Retry và Dead Letter Queue (DLQ).
```

---

## 2. Kết quả phản hồi của AI dựa trên Prompt tối ưu

### I. Bảng so sánh các phương án kiến trúc (Trade-offs)

| Tiêu chí | Phương án 1: Spring `@Async` & ThreadPoolTaskExecutor | Phương án 2: Message Broker (RabbitMQ) | Phương án 3: Distributed Streaming (Apache Kafka) |
| :--- | :--- | :--- | :--- |
| **Bản chất kiến trúc** | Xử lý bất đồng bộ ở mức luồng (Thread-level) trong bộ nhớ RAM của ứng dụng. | Xử lý bất đồng bộ dựa trên hàng đợi tin nhắn trung gian (Message Broker). | Hệ thống phân phối log/sự kiện (Distributed Commit Log). |
| **Độ phức tạp** | **Thấp nhất**. Chỉ cần cấu hình Executor và thêm annotation `@Async` là chạy được. | **Trung bình**. Cần setup máy chủ RabbitMQ và cấu hình kết nối AMQP trong Spring Boot. | **Cao**. Cần setup Cluster Kafka, Zookeeper/KRaft, quản lý partitions và offset. |
| **Độ tin cậy (Mất mát dữ liệu)** | **Rất cao (Rủi ro lớn)**. Tin nhắn lưu trong RAM. Nếu JVM sập hoặc restart, toàn bộ tin chưa gửi sẽ mất sạch. | **Thấp**. Tin nhắn được ghi xuống đĩa (Persistence). Hỗ trợ cơ chế Ack/Nack để gửi lại khi gặp lỗi. | **Cực thấp**. Lưu trữ phân tán bền vững, cho phép Replay (đọc lại tin nhắn cũ) từ đầu. |
| **Quản lý tải (Backpressure)** | **Kém**. Dễ gây tràn bộ nhớ (OutOfMemoryError) nếu hàng đợi trong RAM chứa quá nhiều task (1 triệu task). | **Rất tốt**. Giới hạn tốc độ tiêu thụ qua `prefetch count`, bảo vệ Consumer không bị nghẽn. | **Xuất sắc**. Mô hình kéo (Pull-based) cho phép Consumer tự quyết định tốc độ đọc dữ liệu. |
| **Khả năng mở rộng (Scale)** | **Kém**. Chỉ scale theo chiều dọc (CPU/RAM của instance). Không scale out (nhiều instance) chung một hàng đợi được. | **Tốt**. Dễ dàng scale out bằng cách thêm các instance Consumer chạy song song tiêu thụ chung hàng đợi. | **Cực tốt**. Phân vùng (Partitioning) cho phép scale out số lượng consumer cực lớn song song. |
| **Chi phí vận hành** | **0 USD**. Tận dụng tài nguyên máy chủ hiện tại. | **Trung bình**. Chi phí duy trì cụm RabbitMQ (hoặc dùng CloudAMQP). | **Cao**. Chi phí duy trì cụm Kafka cluster và nhân lực quản trị hệ thống. |

---

### II. Phân tích các kịch bản giả định (What-if Scenarios)

#### 1. Kịch bản A: API bên thứ ba (SMS/Email) bị chậm hoặc sập hoàn toàn
* **Nếu dùng Phương án 1 (Spring `@Async`):** Do hàng đợi nằm trong bộ nhớ RAM, khi cổng gửi tin bị nghẽn, các thread xử lý sẽ bị treo (Blocked) đợi timeout. Hàng đợi RAM sẽ nhanh chóng phình to dẫn đến **OutOfMemoryError (OOM)**, sập toàn bộ ứng dụng Spring Boot chính.
* **Giải pháp với RabbitMQ (Phương án 2):** Sử dụng cơ chế **Retry Policy với Exponential Backoff** (thời gian giãn cách tăng dần) kết hợp với **Dead Letter Queue (DLQ)**. Khi API lỗi, RabbitMQ sẽ gửi tin nhắn vào hàng đợi DLQ sau số lần retry thất bại để xử lý thủ công hoặc gửi lại sau, tránh làm nghẽn hàng đợi chính.

#### 2. Kịch bản B: Server Spring Boot bị sập (Crash/Restart) giữa chừng
* **Nếu dùng Phương án 1 (Spring `@Async`):** Toàn bộ các thông báo đang chờ xử lý trong RAM sẽ biến mất vĩnh viễn mà không có cách nào khôi phục.
* **Giải pháp với RabbitMQ (Phương án 2):** Đánh dấu hàng đợi và tin nhắn ở trạng thái **Durable** và **Persistent**. Khi Server Spring Boot sập và khởi động lại, các message chưa được xác nhận thành công (chưa gửi Ack) vẫn nằm an toàn trên RabbitMQ đĩa và sẽ được gửi lại cho consumer.

#### 3. Kịch bản C: Kích hoạt đồng thời 1 triệu thông báo
* **Nếu dùng Phương án 1 (Spring `@Async`):** Hệ thống sẽ cố gắng đưa 1 triệu luồng xử lý vào hàng đợi. Nếu giới hạn ThreadPool quá nhỏ thì hàng đợi tràn; nếu quá lớn thì chiếm dụng hết luồng xử lý nghiệp vụ chính, gây nghẽn toàn hệ thống.
* **Giải pháp với RabbitMQ (Phương án 2):** Sử dụng kiến trúc tách biệt (Decoupling):
  * **Publisher (API Web):** Nhận yêu cầu và đẩy nhanh 1 triệu message vào RabbitMQ (mất vài giây vì RabbitMQ xử lý ghi đĩa cực nhanh).
  * **Consumer (Worker):** Độc lập hoàn toàn, cấu hình `spring.rabbitmq.listener.simple.prefetch=50` để mỗi lần chỉ kéo 50 tin về xử lý. Do đó, dù có 1 triệu tin nhắn thì server xử lý cũng không bao giờ bị nghẽn hay quá tải CPU.

**Kết luận:** Với quy mô **1 triệu người dùng**, phương án tối ưu nhất về cả hiệu năng, độ tin cậy và chi phí là **Phương án 2 (Sử dụng RabbitMQ làm Message Broker)**.

---

### III. Mã nguồn Java 17 minh họa giải pháp RabbitMQ tối ưu

Dưới đây là mã nguồn Java 17 triển khai Notification Service sử dụng RabbitMQ, tích hợp sẵn cơ chế **Retry** và **Dead Letter Queue (DLQ)** để xử lý lỗi khi gửi tin nhắn thất bại.

#### 1. Cấu hình RabbitMQ (`RabbitMQConfig.java`)

```java
package com.example.notification.config;

import org.springframework.amqp.core.*;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.HashMap;
import java.util.Map;

@Configuration
public class RabbitMQConfig {

    public static final String NOTIFICATION_QUEUE = "notification.queue";
    public static final String NOTIFICATION_EXCHANGE = "notification.exchange";
    public static final String NOTIFICATION_ROUTING_KEY = "notification.routingKey";

    public static final String NOTIFICATION_DLQ = "notification.dlq";
    public static final String NOTIFICATION_DLX = "notification.dlx";
    public static final String NOTIFICATION_DLQ_ROUTING_KEY = "notification.dlq.routingKey";

    // 1. Cấu hình Dead Letter Exchange (DLX) và Dead Letter Queue (DLQ)
    @Bean
    public DirectExchange deadLetterExchange() {
        return new DirectExchange(NOTIFICATION_DLX);
    }

    @Bean
    public Queue deadLetterQueue() {
        return QueueBuilder.durable(NOTIFICATION_DLQ).build();
    }

    @Bean
    public Binding deadLetterBinding() {
        return BindingBuilder.bind(deadLetterQueue())
                .to(deadLetterExchange())
                .with(NOTIFICATION_DLQ_ROUTING_KEY);
    }

    // 2. Cấu hình Exchange và Queue chính (Có liên kết với DLX)
    @Bean
    public DirectExchange mainExchange() {
        return new DirectExchange(NOTIFICATION_EXCHANGE);
    }

    @Bean
    public Queue mainQueue() {
        return QueueBuilder.durable(NOTIFICATION_QUEUE)
                .withArgument("x-dead-letter-exchange", NOTIFICATION_DLX)
                .withArgument("x-dead-letter-routing-key", NOTIFICATION_DLQ_ROUTING_KEY)
                .build();
    }

    @Bean
    public Binding mainBinding() {
        return BindingBuilder.bind(mainQueue())
                .to(mainExchange())
                .with(NOTIFICATION_ROUTING_KEY);
    }
}
```

#### 2. Lớp định nghĩa đối tượng Message (`NotificationMessage.java`)

```java
package com.example.notification.dto;

import java.io.Serializable;

public record NotificationMessage(
        String userId,
        String recipient, // Email hoặc Số điện thoại
        String type,      // "EMAIL" hoặc "SMS"
        String content
) implements Serializable {
    private static final long serialVersionUID = 1L;
}
```

#### 3. Producer gửi tin nhắn (`NotificationProducer.java`)

```java
package com.example.notification.producer;

import com.example.notification.config.RabbitMQConfig;
import com.example.notification.dto.NotificationMessage;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.stereotype.Service;

@Service
public class NotificationProducer {

    private static final Logger log = LoggerFactory.getLogger(NotificationProducer.class);
    private final RabbitTemplate rabbitTemplate;

    public NotificationProducer(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    /**
     * Gửi tin nhắn bất đồng bộ vào hàng đợi RabbitMQ
     */
    public void enqueueNotification(NotificationMessage message) {
        log.info("Đang đưa tin nhắn vào hàng đợi cho User: {}", message.userId());
        rabbitTemplate.convertAndSend(
                RabbitMQConfig.NOTIFICATION_EXCHANGE,
                RabbitMQConfig.NOTIFICATION_ROUTING_KEY,
                message
        );
    }
}
```

#### 4. Consumer tiêu thụ tin nhắn và xử lý lỗi (`NotificationConsumer.java`)

```java
package com.example.notification.consumer;

import com.example.notification.config.RabbitMQConfig;
import com.example.notification.dto.NotificationMessage;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.amqp.support.AmqpHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.stereotype.Service;

@Service
public class NotificationConsumer {

    private static final Logger log = LoggerFactory.getLogger(NotificationConsumer.class);

    /**
     * Lắng nghe hàng đợi chính. Cấu hình tự động retry nằm trong application.yml
     */
    @RabbitListener(queues = RabbitMQConfig.NOTIFICATION_QUEUE)
    public void consumeNotification(NotificationMessage message, @Header(AmqpHeaders.DELIVERY_TAG) long deliveryTag) {
        log.info("Nhận tin nhắn xử lý gửi thông báo cho User: {} qua {}", message.userId(), message.type());
        
        try {
            // Giả lập logic kết nối API bên thứ ba gửi email/SMS
            sendToGateway(message);
            log.info("Gửi thông báo thành công cho User: {}", message.userId());
        } catch (Exception e) {
            log.error("Lỗi khi gửi thông báo cho User: {}. Chi tiết: {}", message.userId(), e.getMessage());
            // Ném ra Exception để kích hoạt cơ chế Spring AMQP Retry. 
            // Sau khi vượt quá số lần retry cấu hình, message sẽ được tự động chuyển sang DLQ.
            throw new RuntimeException("Gửi thông báo thất bại, đang kích hoạt retry...", e);
        }
    }

    private void sendToGateway(NotificationMessage message) throws Exception {
        // Giả lập rủi ro: Nếu ID user là "test-fail", giả lập API sập
        if ("test-fail".equals(message.userId())) {
            throw new Exception("Gateway SMS/Email phản hồi lỗi 503 Service Unavailable");
        }
        // Giả lập xử lý mất 100ms
        Thread.sleep(100);
    }
}
```

#### 5. Cấu hình retry trong file `application.yml`

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
    listener:
      simple:
        # Giới hạn số lượng tin nhắn kéo về RAM mỗi lần trên mỗi worker
        prefetch: 50
        # Sử dụng cơ chế Auto-ack của Spring AMQP
        acknowledge-mode: auto
        retry:
          enabled: true
          # Tối đa 3 lần thử lại (1 lần chính và 2 lần retry)
          max-attempts: 3
          # Thời gian chờ ban đầu trước khi thử lại (2 giây)
          initial-interval: 2000ms
          # Hệ số nhân thời gian chờ cho các lần retry tiếp theo (Exponential Backoff)
          multiplier: 2.0
          # Thời gian chờ tối đa giữa các lần retry
          max-interval: 10000ms
```
