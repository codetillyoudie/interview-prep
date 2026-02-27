# Saga Pattern - Complete Guide

## 🎯 What is the Saga Pattern?

The **Saga Pattern** is a design pattern for managing distributed transactions across multiple microservices or distributed systems. Unlike traditional ACID transactions that use two-phase commit (2PC), Sagas break down a long-running transaction into a series of smaller, local transactions that can be executed independently.

**Key Idea:** If a step fails, you execute compensating actions to undo the previous steps, rather than rolling back the entire transaction.

---

## 🤔 Why Do We Need Sagas?

### **Problem with Traditional Transactions (2PC)**

In a distributed system, you can't use traditional ACID transactions across services because:

1. **Lock Duration:** Long-running transactions hold locks for too long
2. **Availability:** If one service is down, entire transaction blocks
3. **Scalability:** Distributed locks don't scale well
4. **Network Partitions:** 2PC can't handle network failures gracefully

### **Example Problem:**

Imagine an e-commerce order:
1. Create order in Order Service
2. Reserve inventory in Inventory Service
3. Charge payment in Payment Service
4. Send notification in Notification Service

If step 3 fails, you need to:
- Cancel the order
- Release the inventory
- Don't send notification

Traditional 2PC would lock all services until completion. Saga pattern allows each step to commit independently and uses compensating actions if something fails.

---

## 🏗️ How Saga Pattern Works

### **Basic Concept:**

1. **Break transaction into steps** - Each step is a local transaction
2. **Each step commits immediately** - No distributed locks
3. **If step fails, execute compensating actions** - Undo previous steps in reverse order
4. **Eventually consistent** - System reaches consistent state eventually

### **Example Flow:**

```
Order Saga:
1. Create Order (Order Service) ✅
2. Reserve Inventory (Inventory Service) ✅
3. Charge Payment (Payment Service) ❌ FAILS
4. Compensate: Release Inventory (Inventory Service) ✅
5. Compensate: Cancel Order (Order Service) ✅
```

---

## 📋 Two Types of Saga Patterns

### **1. Choreography-Based Saga**

Each service knows what to do and publishes events. Services listen to events and react.

**How it works:**
- Each service performs its local transaction
- Publishes an event when done
- Other services listen and react
- If failure, service publishes compensation event

**Example:**
```
Order Service:
  - Creates order
  - Publishes "OrderCreated" event

Inventory Service (listens):
  - Receives "OrderCreated" event
  - Reserves inventory
  - Publishes "InventoryReserved" event

Payment Service (listens):
  - Receives "InventoryReserved" event
  - Charges payment
  - Publishes "PaymentCharged" event (or "PaymentFailed")

If PaymentFailed:
  - Inventory Service listens, publishes "ReleaseInventory" event
  - Order Service listens, publishes "CancelOrder" event
```

**Pros:**
- ✅ Decoupled services
- ✅ No single point of failure
- ✅ Services are autonomous

**Cons:**
- ❌ Hard to understand flow (distributed logic)
- ❌ Difficult to debug
- ❌ Risk of cyclic dependencies
- ❌ No central coordinator

---

### **2. Orchestration-Based Saga**

A central orchestrator (saga coordinator) manages the workflow and tells each service what to do.

**How it works:**
- Orchestrator maintains saga state
- Orchestrator calls services in sequence
- Each service performs local transaction
- If failure, orchestrator calls compensating actions in reverse

**Example:**
```
Saga Orchestrator:
  1. Call Order Service: createOrder()
  2. Call Inventory Service: reserveInventory()
  3. Call Payment Service: chargePayment() ❌ FAILS
  4. Call Inventory Service: releaseInventory() (compensate)
  5. Call Order Service: cancelOrder() (compensate)
```

**Pros:**
- ✅ Centralized control and visibility
- ✅ Easier to understand and debug
- ✅ No cyclic dependencies
- ✅ Better error handling

**Cons:**
- ❌ Single point of failure (orchestrator)
- ❌ Additional service to maintain
- ❌ Tighter coupling

---

## 💻 Code Examples

### **Choreography-Based Saga (Event-Driven)**

```java
// Order Service
@Service
public class OrderService {
    @Autowired
    private EventPublisher eventPublisher;
    
    public void createOrder(Order order) {
        // Local transaction
        orderRepository.save(order);
        
        // Publish event
        eventPublisher.publish(new OrderCreatedEvent(order.getId()));
    }
    
    @EventListener
    public void handlePaymentFailed(PaymentFailedEvent event) {
        // Compensating action
        orderRepository.cancel(event.getOrderId());
    }
}

// Inventory Service
@Service
public class InventoryService {
    @Autowired
    private EventPublisher eventPublisher;
    
    @EventListener
    public void handleOrderCreated(OrderCreatedEvent event) {
        try {
            // Local transaction
            inventoryRepository.reserve(event.getOrderId());
            
            // Publish success event
            eventPublisher.publish(new InventoryReservedEvent(event.getOrderId()));
        } catch (Exception e) {
            // Publish failure event
            eventPublisher.publish(new InventoryReservationFailedEvent(event.getOrderId()));
        }
    }
    
    @EventListener
    public void handlePaymentFailed(PaymentFailedEvent event) {
        // Compensating action
        inventoryRepository.release(event.getOrderId());
    }
}

// Payment Service
@Service
public class PaymentService {
    @Autowired
    private EventPublisher eventPublisher;
    
    @EventListener
    public void handleInventoryReserved(InventoryReservedEvent event) {
        try {
            // Local transaction
            paymentRepository.charge(event.getOrderId());
            
            // Publish success event
            eventPublisher.publish(new PaymentChargedEvent(event.getOrderId()));
        } catch (Exception e) {
            // Publish failure event
            eventPublisher.publish(new PaymentFailedEvent(event.getOrderId()));
        }
    }
}
```

---

### **Orchestration-Based Saga**

```java
// Saga Orchestrator
@Service
public class OrderSagaOrchestrator {
    @Autowired
    private OrderService orderService;
    
    @Autowired
    private InventoryService inventoryService;
    
    @Autowired
    private PaymentService paymentService;
    
    @Autowired
    private SagaStateRepository sagaStateRepository;
    
    public void executeOrderSaga(OrderRequest request) {
        String sagaId = UUID.randomUUID().toString();
        SagaState sagaState = new SagaState(sagaId);
        
        try {
            // Step 1: Create Order
            Order order = orderService.createOrder(request);
            sagaState.addStep(new SagaStep("CREATE_ORDER", order.getId()));
            sagaStateRepository.save(sagaState);
            
            // Step 2: Reserve Inventory
            inventoryService.reserveInventory(order.getId());
            sagaState.addStep(new SagaStep("RESERVE_INVENTORY", order.getId()));
            sagaStateRepository.save(sagaState);
            
            // Step 3: Charge Payment
            paymentService.chargePayment(order.getId());
            sagaState.addStep(new SagaStep("CHARGE_PAYMENT", order.getId()));
            sagaStateRepository.save(sagaState);
            
            // Success
            sagaState.setStatus(SagaStatus.COMPLETED);
            sagaStateRepository.save(sagaState);
            
        } catch (Exception e) {
            // Compensate in reverse order
            compensate(sagaState);
        }
    }
    
    private void compensate(SagaState sagaState) {
        sagaState.setStatus(SagaStatus.COMPENSATING);
        sagaStateRepository.save(sagaState);
        
        // Execute compensating actions in reverse order
        List<SagaStep> steps = sagaState.getSteps();
        Collections.reverse(steps);
        
        for (SagaStep step : steps) {
            try {
                switch (step.getAction()) {
                    case "CHARGE_PAYMENT":
                        paymentService.refund(step.getOrderId());
                        break;
                    case "RESERVE_INVENTORY":
                        inventoryService.releaseInventory(step.getOrderId());
                        break;
                    case "CREATE_ORDER":
                        orderService.cancelOrder(step.getOrderId());
                        break;
                }
            } catch (Exception e) {
                // Log compensation failure
                // May need manual intervention
                sagaState.setStatus(SagaStatus.COMPENSATION_FAILED);
                sagaStateRepository.save(sagaState);
            }
        }
        
        sagaState.setStatus(SagaStatus.COMPENSATED);
        sagaStateRepository.save(sagaState);
    }
}
```

---

## 🎯 Real-World Examples

### **1. E-Commerce Order Processing**

**Scenario:** User places order
- Create order
- Reserve inventory
- Charge payment
- Send confirmation email

**Saga Steps:**
1. Create Order → OrderCreated
2. Reserve Inventory → InventoryReserved
3. Charge Payment → PaymentCharged
4. Send Email → EmailSent

**If Payment Fails:**
1. Refund (if already charged)
2. Release Inventory
3. Cancel Order
4. Send Cancellation Email

---

### **2. File Upload in Dropbox (from our design)**

**Scenario:** User uploads file
- Create file metadata
- Upload chunks to storage
- Update metadata with chunk references
- Notify other devices

**Saga Steps:**
1. Create File Metadata → MetadataCreated
2. Upload Chunk 1 → Chunk1Uploaded
3. Upload Chunk 2 → Chunk2Uploaded
4. Upload Chunk 3 → Chunk3Uploaded
5. Update Metadata → MetadataUpdated
6. Notify Devices → Notified

**If Chunk 2 Upload Fails:**
1. Delete Chunk 1 (compensate)
2. Delete Metadata (compensate)
3. Notify user of failure

---

### **3. Hotel Booking System**

**Scenario:** Book hotel room
- Create booking
- Reserve room
- Charge credit card
- Send confirmation

**Saga Steps:**
1. Create Booking → BookingCreated
2. Reserve Room → RoomReserved
3. Charge Card → CardCharged
4. Send Confirmation → ConfirmationSent

**If Room Already Reserved:**
1. Refund Card (compensate)
2. Cancel Booking (compensate)
3. Send Apology Email

---

## ⚖️ Trade-offs

### **Saga Pattern vs 2PC (Two-Phase Commit)**

| Aspect | Saga Pattern | 2PC |
|--------|-------------|-----|
| **Locks** | No distributed locks | Long-lived locks |
| **Availability** | High (services independent) | Low (all must be up) |
| **Consistency** | Eventually consistent | Strong consistency |
| **Performance** | Better (no blocking) | Worse (blocking) |
| **Complexity** | Higher (compensation logic) | Lower (simple rollback) |
| **Use Case** | Long-running transactions | Short transactions |

---

## ✅ When to Use Saga Pattern

### **Use Saga When:**
- ✅ Long-running transactions (seconds/minutes)
- ✅ Multiple microservices involved
- ✅ High availability required
- ✅ Services can be temporarily unavailable
- ✅ Eventual consistency is acceptable
- ✅ Need to scale horizontally

### **Don't Use Saga When:**
- ❌ Strong consistency required immediately
- ❌ Short transactions (< 1 second)
- ❌ Simple single-service operations
- ❌ Can't implement compensation logic
- ❌ Compensation is too complex or impossible

---

## 🚨 Challenges & Solutions

### **Challenge 1: Compensation Failures**

**Problem:** What if compensation itself fails?

**Solution:**
- Implement retry logic with exponential backoff
- Log compensation failures for manual intervention
- Use dead-letter queue for failed compensations
- Implement idempotent compensation operations

---

### **Challenge 2: Partial Completion**

**Problem:** What if saga is partially completed and system crashes?

**Solution:**
- Persist saga state after each step
- Implement saga recovery mechanism
- On restart, check saga state and continue/compensate
- Use idempotent operations

---

### **Challenge 3: Compensating Non-Reversible Operations**

**Problem:** Some operations can't be compensated (e.g., sending email)

**Solution:**
- Design operations to be reversible when possible
- For non-reversible operations, send compensating actions (e.g., cancellation email)
- Document which operations are non-reversible
- Consider making them the last step

---

### **Challenge 4: Concurrent Sagas**

**Problem:** Multiple sagas operating on same resource

**Solution:**
- Use optimistic locking
- Implement conflict detection
- Use version numbers/timestamps
- Consider using distributed locks for critical sections

---

## 📊 Saga State Management

### **Saga States:**

```
PENDING → EXECUTING → COMPLETED
              ↓
         COMPENSATING → COMPENSATED
              ↓
         FAILED
```

### **State Persistence:**

```java
@Entity
public class SagaState {
    private String sagaId;
    private SagaStatus status;
    private List<SagaStep> steps;
    private String currentStep;
    private Map<String, Object> context;
    private LocalDateTime createdAt;
    private LocalDateTime updatedAt;
}
```

---

## 🔍 Best Practices

### **1. Make Operations Idempotent**
- Same operation called multiple times = same result
- Use unique IDs for each operation
- Check if operation already completed

### **2. Design Compensatable Operations**
- Every operation should have a compensating action
- Compensation should restore original state
- Make compensation idempotent too

### **3. Implement Saga Recovery**
- Persist saga state
- On failure, recover and continue/compensate
- Handle partial completions

### **4. Use Timeouts**
- Set timeouts for each step
- If timeout, trigger compensation
- Prevent sagas from hanging forever

### **5. Monitor and Alert**
- Track saga success/failure rates
- Alert on compensation failures
- Monitor saga duration
- Set up dashboards

---

## 🛠️ Implementation Libraries

### **Java:**
- **Eventuate Tram Saga** - Orchestration-based
- **Axon Framework** - Supports both patterns
- **Camunda** - Workflow engine with saga support

### **.NET:**
- **MassTransit** - Message-based saga
- **NServiceBus** - Saga support built-in

### **Node.js:**
- **Temporal** - Workflow engine
- **Orchestrate** - Saga orchestration

### **Python:**
- **Temporal Python SDK**
- **Prefect** - Workflow orchestration

---

## 📝 Interview Questions

### **Q1: Explain Saga Pattern**
- Break down distributed transaction into steps
- Each step commits independently
- Use compensating actions on failure
- Eventually consistent

### **Q2: Choreography vs Orchestration?**
- **Choreography:** Event-driven, decentralized, services react to events
- **Orchestration:** Central coordinator, centralized control, easier to debug

### **Q3: What if compensation fails?**
- Retry with exponential backoff
- Log for manual intervention
- Dead-letter queue
- Make compensation idempotent

### **Q4: How to handle partial completion?**
- Persist saga state after each step
- Implement recovery mechanism
- On restart, check state and continue/compensate
- Use idempotent operations

### **Q5: When to use Saga vs 2PC?**
- **Saga:** Long-running, high availability, eventual consistency OK
- **2PC:** Short transactions, strong consistency required, all services must be available

---

## 🎓 Key Takeaways

1. **Saga Pattern** manages distributed transactions without distributed locks
2. **Two types:** Choreography (event-driven) and Orchestration (centralized)
3. **Compensating actions** undo previous steps on failure
4. **Eventually consistent** - not immediately consistent
5. **Use for long-running transactions** across microservices
6. **Make operations idempotent** for reliability
7. **Persist saga state** for recovery
8. **Design compensatable operations** from the start

---

**Remember:** Saga pattern is about managing distributed transactions in a way that maintains availability and scalability, at the cost of immediate consistency. It's a fundamental pattern for microservices architecture.
