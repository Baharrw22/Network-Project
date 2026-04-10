[BaharNetwork002.py](https://github.com/user-attachments/files/26637284/BaharNetwork002.py)
# Network-Projectimport os
from cryptography import x509
from cryptography.x509.oid import NameOID
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa
from datetime import datetime, timedelta, timezone

# Generate private key
key = rsa.generate_private_key(public_exponent=65537, key_size=2048)

# Generate a self-signed certificate
subject = issuer = x509.Name([x509.NameAttribute(NameOID.COMMON_NAME, u"localhost")])
cert = x509.CertificateBuilder().subject_name(subject).issuer_name(issuer).public_key(
    key.public_key()).serial_number(x509.random_serial_number()).not_valid_before(
    datetime.now(timezone.utc)).not_valid_after(datetime.now(timezone.utc) + timedelta(days=365)
    ).add_extension(x509.SubjectAlternativeName([x509.DNSName(u"localhost")]), critical=False
    ).sign(key, hashes.SHA256())

# Write files
with open("key.pem", "wb") as f:
    f.write(key.private_bytes(serialization.Encoding.PEM, serialization.PrivateFormat.TraditionalOpenSSL, serialization.NoEncryption()))
with open("cert.pem", "wb") as f:
    f.write(cert.public_bytes(serialization.Encoding.PEM))

print("Certificates generated successfully!")
