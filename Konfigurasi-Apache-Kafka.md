```
# Aktifkan listener dengan SASL/PLAINTEXT
listeners=SASL_PLAINTEXT://0.0.0.0:9092
advertised.listeners=SASL_PLAINTEXT://your.kafka.broker.address:9092

# Konfigurasi keamanan
security.inter.broker.protocol=SASL_PLAINTEXT
sasl.mechanism.inter.broker.protocol=SCRAM-SHA-256

# Tambahkan mekanisme SASL yang diizinkan
sasl.enabled.mechanisms=SCRAM-SHA-256,SCRAM-SHA-512

```