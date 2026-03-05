# Learning Roadmap: Apache Airflow - Workflow Orchestration

## Your Learning Journey

Master **Apache Airflow** - the most popular workflow orchestration platform. Essential for data pipelines and automation.

## What is Apache Airflow?

**Airflow** is a platform to programmatically author, schedule, and monitor workflows as Directed Acyclic Graphs (DAGs).

### Why Airflow?
- 🔄 **Orchestration**: Coordinate complex data pipelines
- 📅 **Scheduling**: Cron on steroids
- 🔍 **Monitoring**: Built-in UI for pipeline visibility
- 🐍 **Python-First**: Define workflows in Python
- 💼 **Industry Standard**: Used at Airbnb, Twitter, Netflix

### Airflow vs Alternatives

| Tool | Use Case | Complexity |
|------|----------|------------|
| **Airflow** | Complex DAGs, retries, sensors | Medium-High |
| **Prefect** | Modern alternative, better DX | Medium |
| **Dagster** | Data-aware pipelines | Medium |
| **Temporal** | Long-running workflows | High |
| **Cron** | Simple scheduling | Low |

**Use Airflow when**: Multiple dependencies, retries needed, monitoring required

## Prerequisites (Week 0)

- [ ] Python 3.8+ knowledge
- [ ] SQL basics
- [ ] Understanding of data pipelines
- [ ] Docker (for deployment)
- [ ] Completed Kafka basics (many integrations!)

**Time**: 1 hour
**Cost**: $0

## Phase 1: Airflow Fundamentals (Week 1-2)

### Goal
Write and schedule your first DAGs.

### Exercises
1. **Exercise 01: Installation & First DAG** ⭐ START HERE
   - Install Airflow (pip/docker)
   - Airflow webserver and scheduler
   - Write "Hello World" DAG
   - Task dependencies
   - **Time**: 3-4 hours

2. **Exercise 02: Operators**
   - BashOperator
   - PythonOperator
   - EmailOperator
   - Task arguments (op_kwargs)
   - **Time**: 3-4 hours

3. **Exercise 03: Task Dependencies**
   - Linear: task1 >> task2 >> task3
   - Branching: task1 >> [task2, task3]
   - Cross dependencies
   - Trigger rules
   - **Time**: 2-3 hours

4. **Exercise 04: Scheduling & Backfilling**
   - Cron expressions
   - start_date and catchup
   - Backfill historical runs
   - Execution date vs logical date
   - **Time**: 3-4 hours

5. **Exercise 05: XComs (Cross-Communication)**
   - Share data between tasks
   - Push/pull from XCom
   - Limitations (size, serialization)
   - **Time**: 2-3 hours

**Checkpoint**: ✅ Can write DAGs, schedule jobs, pass data between tasks

**Total Time**: 13-18 hours

## Phase 2: Advanced Operators (Week 3)

### Exercises
6. **Exercise 06: Sensors**
   - FileSensor, HttpSensor
   - Poke vs reschedule mode
   - Timeout configuration
   - **Time**: 3-4 hours

7. **Exercise 07: Database Operators**
   - PostgresOperator
   - MySqlOperator
   - Execute SQL from DAGs
   - **Time**: 2-3 hours
   - **Integration**: Your PostgreSQL knowledge!

8. **Exercise 08: Kafka Integration** ⭐ POWERFUL
   - KafkaProducerOperator
   - KafkaConsumerSensor
   - Trigger DAGs from Kafka
   - **Time**: 4-5 hours
   - **Integration**: Your Kafka expertise!

9. **Exercise 09: Docker Operator**
   - Run tasks in containers
   - Isolation and reproducibility
   - Pass environment variables
   - **Time**: 3-4 hours

10. **Exercise 10: TaskFlow API** (Airflow 2.0+)
    - @task decorator
    - Automatic XCom handling
    - Cleaner DAG code
    - **Time**: 3-4 hours

**Checkpoint**: ✅ Use advanced operators, integrate with databases and Kafka

**Total Time**: 15-20 hours

## Phase 3: Production Patterns (Week 4)

### Exercises
11. **Exercise 11: Error Handling**
    - Retries and retry_delay
    - on_failure_callback
    - SLAs and alerting
    - **Time**: 3-4 hours

12. **Exercise 12: Dynamic DAGs**
    - Generate tasks programmatically
    - DAG factory pattern
    - Configuration-driven DAGs
    - **Time**: 4-5 hours

13. **Exercise 13: Branching & Conditionals**
    - BranchPythonOperator
    - ShortCircuitOperator
    - trigger_rule strategies
    - **Time**: 3-4 hours

14. **Exercise 14: SubDAGs & TaskGroups**
    - Organize complex workflows
    - TaskGroup (modern approach)
    - SubDAG (legacy, avoid)
    - **Time**: 3-4 hours

15. **Exercise 15: Variables & Connections**
    - Airflow Variables
    - Connections for credentials
    - Environment-specific config
    - **Time**: 2-3 hours

**Checkpoint**: ✅ Production-ready DAGs with error handling

**Total Time**: 15-20 hours

## Phase 4: Deployment & Scaling (Week 5-6)

### Exercises
16. **Exercise 16: Executors**
    - SequentialExecutor (dev)
    - LocalExecutor (single machine)
    - CeleryExecutor (distributed)
    - KubernetesExecutor (K8s pods)
    - **Time**: 4-5 hours

17. **Exercise 17: Airflow on Kubernetes** ⭐ RECOMMENDED
    - Helm chart installation
    - KubernetesExecutor
    - Pod template customization
    - **Time**: 5-6 hours
    - **Integration**: Your K8s knowledge!

18. **Exercise 18: Monitoring & Logging**
    - Airflow UI metrics
    - Log aggregation (Elasticsearch)
    - StatsD integration
    - **Time**: 4-5 hours

19. **Exercise 19: Security**
    - RBAC (Role-Based Access)
    - Authentication (LDAP, OAuth)
    - Secrets backend (Vault, AWS Secrets)
    - **Time**: 4-5 hours

20. **Exercise 20: Performance Tuning**
    - Parallelism settings
    - Pool management
    - DAG optimization
    - **Time**: 3-4 hours

**Checkpoint**: ✅ Airflow running on K8s, scaled and secured

**Total Time**: 20-25 hours

## Phase 5: Data Engineering Patterns (Week 7)

### Exercises
21. **Exercise 21: ETL Pipeline**
    - Extract from source (API/DB)
    - Transform with Python
    - Load to warehouse
    - **Time**: 5-6 hours

22. **Exercise 22: Streaming + Batch** ⭐ ADVANCED
    - Lambda architecture
    - Kafka → Airflow → ClickHouse
    - Batch aggregations
    - **Time**: 6-8 hours
    - **Integration**: Kafka + ClickHouse!

23. **Exercise 23: Data Quality Checks**
    - Great Expectations integration
    - Custom quality sensors
    - Fail pipeline on bad data
    - **Time**: 4-5 hours

24. **Exercise 24: Incremental Processing**
    - Checkpoint patterns
    - Watermarks
    - Idempotent pipelines
    - **Time**: 4-5 hours

25. **Exercise 25: Orchestrating dbt**
    - DbtOperator
    - Run dbt models in Airflow
    - Test and document
    - **Time**: 4-5 hours
    - **Integration**: dbt path!

**Checkpoint**: ✅ Complete data pipelines with quality checks

**Total Time**: 23-29 hours

## Phase 6: Complete Project (Week 8-10)

### Project: Real-Time + Batch Data Platform

**Architecture**:
```
Kafka → Airflow DAGs → ClickHouse
         ↓
    PostgreSQL (metadata)
         ↓
    Grafana (dashboards)
```

**Pipelines**:
1. **Real-time ingestion** (Kafka → ClickHouse)
2. **Batch aggregations** (daily rollups)
3. **Data quality checks** (Great Expectations)
4. **Reporting** (generate daily reports)
5. **Alerting** (SLA violations)

**Requirements**:
- 10+ DAGs
- Error handling and retries
- Monitoring dashboards
- Running on Kubernetes
- Full documentation

**Time**: 30-40 hours

**Total Time**: 30-40 hours

## Complete Learning Time

| Phase | Hours | Weeks |
|-------|-------|-------|
| Phase 1: Fundamentals | 13-18 | 2 |
| Phase 2: Advanced | 15-20 | 1 |
| Phase 3: Production | 15-20 | 1 |
| Phase 4: Deployment | 20-25 | 2 |
| Phase 5: Data Patterns | 23-29 | 1 |
| Phase 6: Project | 30-40 | 3 |
| **Total** | **116-152** | **10** |

## Integration with Other Paths

- **Kafka**: Trigger DAGs from Kafka, orchestrate stream processing
- **ClickHouse**: Schedule data loads and aggregations
- **dbt**: Run dbt transformations
- **PostgreSQL**: Source and destination for ETL
- **Kubernetes**: Deploy Airflow at scale

## Resources

- **Official Docs**: airflow.apache.org
- **Book**: "Data Pipelines with Apache Airflow"
- **Course**: Astronomer Academy (free)

## Success Metrics

✅ Can write complex DAGs  
✅ Production deployment on K8s  
✅ Orchestrate multi-step data pipelines  
✅ Integrate with Kafka and databases  

**Start with Phase 1, deploy on K8s in Phase 4, and build complete data platform!** 🔄✨
