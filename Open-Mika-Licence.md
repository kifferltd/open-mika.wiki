# LICENSE.txt file for Mika

Parts of the Mika source code are derived from the Wonka project, and are copyright Punch Telematix. Other parts have been developed by Chris Gray trading as /k/ Embedded Java Solutions or bu Kiffer Ltd. Both the Punch Telematix portions (since 10 July 2007) and the /k/ Embedded Java Solutions and Kiffer Ltd portions are licensed under the Mika BSD License, see below. This license applies to all files marked as being copyright Punch Telematix, /k/ Embedded Java Solutions, Kiffer Ltd or ACUNIA NV.

Parts of the class libraries are taken from the GNU Classpath project, and are covered by the Classpath license (GPL + exception). This applies to the following files: 
 * vm-cmp/security/provider/any/java/java/security/cert/CertPath.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertPathBuilderException.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertPathBuilderResult.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertPathBuilderSpi.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertPathParameters.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertPathValidator.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertPathValidatorException.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertPathValidatorResult.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertPathValidatorSpi.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertSelector.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertStore.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertStoreParameters.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertStoreException.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertStoreSpi.java
 * vm-cmp/security/provider/any/java/java/security/cert/PKIXCertPathChecker.java
 * vm-cmp/security/provider/any/java/java/security/cert/CRLSelector.java
 * vm-cmp/security/provider/any/java/java/security/cert/PKIXCertPathBuilderResult.java
 * vm-cmp/security/provider/any/java/java/security/cert/PKIXBuilderParameters.java
 * vm-cmp/security/provider/any/java/java/security/cert/CollectionCertStoreParameters.java
 * vm-cmp/security/provider/any/java/java/security/cert/PKIXCertPathValidatorResult.javaath.
 * vm-cmp/security/provider/any/java/java/security/cert/PKIXParameters.java
 * vm-cmp/security/provider/any/java/java/security/cert/PolicyNode.java
 * vm-cmp/security/provider/any/java/java/security/cert/PolicyQualifierInfo.java
 * vm-cmp/security/provider/any/java/java/security/cert/TrustAnchor.java
 * vm-cmp/security/provider/any/java/java/security/cert/X509CertSelector.java
 * vm-cmp/security/provider/any/java/java/security/cert/X509CRLSelector.java
 * vm-cmp/jar/java/gnu/java/io/ASN1ParsingException.java
 * vm-cmp/jar/java/gnu/java/io/Base64InputStream.java
 * vm-cmp/jar/java/gnu/java/security/pkcs/PKCS7SignedData.java
 * vm-cmp/jar/none/gnu/java/security/der/DERValue.java
 * vm-cmp/jar/none/gnu/java/security/der/DERReader.java
 * vm-cmp/jar/none/gnu/java/security/Engine.java
 * vm-cmp/jar/none/gnu/java/security/OID.java
 * vm-cmp/jar/java/gnu/java/security/pkcs/SignerInfo.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/PolicyConstraint.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/GeneralNames.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/ReasonCode.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/SubjectAlternativeNames.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/AuthorityKeyIdentifier.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/BasicConstraints.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/CRLNumber.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/CertificatePolicies.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/PrivateKeyUsagePeriod.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/SubjectKeyIdentifier.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/Extension.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/IssuerAlternativeNames.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/KeyUsage.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/ExtendedKeyUsage.java
 * vm-cmp/jar/java/gnu/java/security/x509/ext/PolicyMappings.java
 * vm-cmp/jar/java/gnu/java/security/x509/X509CRLSelectorImpl.java
 * vm-cmp/jar/java/gnu/java/security/x509/X509CertPath.java
 * vm-cmp/jar/java/gnu/java/security/x509/X509CRL.java
 * vm-cmp/jar/java/gnu/java/security/x509/Util.java
 * vm-cmp/jar/java/gnu/java/security/x509/X500DistinguishedName.java
 * vm-cmp/jar/java/gnu/java/security/x509/PolicyNodeImpl.java
 * vm-cmp/jar/java/gnu/java/security/x509/X509CertSelectorImpl.java
 * vm-cmp/jar/java/gnu/java/security/x509/X509CRLEntry.java
 * vm-cmp/jar/java/gnu/java/security/x509/X509Certificate.java
 * vm-cmp/jar/java/gnu/java/security/x509/GnuPKIExtension.java
 * vm-cmp/jar/java/gnu/java/security/ber/BERValue.java
 * vm-cmp/jar/java/gnu/java/security/ber/BER.java
 * vm-cmp/jar/java/gnu/java/security/ber/BERReader.java
 * vm-cmp/jar/java/gnu/java/security/ber/BEREncodingException.java
 * vm-cmp/jar/java/gnu/java/security/der/DER.java
 * vm-cmp/jar/java/gnu/java/security/der/DEREncodingException.java
 * vm-cmp/jar/java/gnu/java/security/der/BitString.java
 * vm-cmp/jar/java/gnu/java/security/der/DERValue.java
 * vm-cmp/jar/java/gnu/java/security/der/DERWriter.java
 * vm-cmp/jar/java/gnu/java/security/der/DERReader.java
 * vm-cmp/jar/java/gnu/java/security/provider/DiffieHellmanKeyFactoryImpl.java
 * vm-cmp/jar/java/gnu/java/security/provider/X509CertificateFactory.java
 * vm-cmp/jar/java/gnu/java/security/provider/EncodedKeyFactory.java
 * vm-cmp/jar/java/gnu/java/security/provider/GnuRSAPrivateKey.java
 * vm-cmp/jar/java/gnu/java/security/provider/DSAKeyPairGenerator.java
 * vm-cmp/jar/java/gnu/java/security/provider/DefaultPolicy.java
 * vm-cmp/jar/java/gnu/java/security/provider/GnuRSAPublicKey.java
 * vm-cmp/jar/java/gnu/java/security/provider/SHA1PRNG.java
 * vm-cmp/jar/java/gnu/java/security/provider/DiffieHellmanKeyPairGeneratorImpl.java
 * vm-cmp/jar/java/gnu/java/security/provider/DSAKeyFactory.java
 * vm-cmp/jar/java/gnu/java/security/provider/CollectionCertStoreImpl.java
 * vm-cmp/jar/java/gnu/java/security/provider/SHA.java
 * vm-cmp/jar/java/gnu/java/security/provider/GnuDSAPrivateKey.java
 * vm-cmp/jar/java/gnu/java/security/provider/GnuDHPublicKey.java
 * vm-cmp/jar/java/gnu/java/security/provider/MD2withRSA.java
 * vm-cmp/jar/java/gnu/java/security/provider/MD5.java
 * vm-cmp/jar/java/gnu/java/security/provider/DSAParameterGenerator.java
 * vm-cmp/jar/java/gnu/java/security/provider/RSA.java
 * vm-cmp/jar/java/gnu/java/security/provider/RSAKeyFactory.java
 * vm-cmp/jar/java/gnu/java/security/provider/MD4withRSA.java
 * vm-cmp/jar/java/gnu/java/security/provider/GnuDSAPublicKey.java
 * vm-cmp/jar/java/gnu/java/security/provider/MD5withRSA.java
 * vm-cmp/jar/java/gnu/java/security/provider/Gnu.java
 * vm-cmp/jar/java/gnu/java/security/provider/DSASignature.java
 * vm-cmp/jar/java/gnu/java/security/provider/DSAParameters.java
 * vm-cmp/jar/java/gnu/java/security/provider/SHA1withRSA.java
 * vm-cmp/jar/java/gnu/java/security/provider/PKIXCertPathValidatorImpl.java
 * vm-cmp/jar/java/gnu/java/security/action/.svn/text-base/GetPropertyAction.java.svn-base
 * vm-cmp/jar/java/gnu/java/security/action/.svn/text-base/SetAccessibleAction.java.svn-base
 * vm-cmp/jar/java/gnu/java/security/action/.svn/text-base/GetSecurityPropertyAction.java.svn-base
 * vm-cmp/jar/java/gnu/java/security/action/GetPropertyAction.java
 * vm-cmp/jar/java/gnu/java/security/action/SetAccessibleAction.java
 * vm-cmp/jar/java/gnu/java/security/action/GetSecurityPropertyAction.java
 * vm-cmp/jar/java/gnu/java/security/util/.svn/text-base/Prime.java.svn-base
 * vm-cmp/jar/java/gnu/java/security/util/Prime.java
 * vm-cmp/jar/java/gnu/java/security/PolicyFile.java
 * vm-cmp/jar/java/gnu/java/security/Engine.java
 * vm-cmp/jar/java/gnu/java/security/OID.java
 * vm-cmp/jar/java/gnu/javax/crypto/.svn/text-base/RSACipherImpl.java.svn-base
 * vm-cmp/jar/java/gnu/javax/crypto/.svn/text-base/DiffieHellmanImpl.java.svn-base
 * vm-cmp/jar/java/gnu/javax/crypto/.svn/text-base/GnuDHPrivateKey.java.svn-base
 * vm-cmp/jar/java/gnu/javax/crypto/DiffieHellmanImpl.java
 * vm-cmp/jar/java/gnu/javax/crypto/RSACipherImpl.java
 * vm-cmp/jar/java/gnu/javax/crypto/GnuDHPrivateKey.java
 * vm-ext/crypto/java/javax/crypto/.svn/text-base/KeyAgreement.java.svn-base
 * vm-ext/crypto/java/javax/crypto/.svn/text-base/KeyAgreementSpi.java.svn-base
 * vm-ext/crypto/java/javax/crypto/KeyAgreement.java
 * vm-ext/crypto/java/javax/crypto/KeyAgreementSpi.java

Parts of the class libraries are taken from the Apache Harmony project, and
are covered by the Apache license Version 2.0. This applies to
the following files:
 * vm-cmp/security/java2/java/java/security/Signature.java
 * vm-cmp/security/provider/none/java/java/security/.svn/text-base/Provider.java.svn-base
 * vm-cmp/security/provider/none/java/java/security/cert/CertificateEncodingException.java
 * vm-cmp/security/provider/none/java/java/security/cert/CertificateException.java
 * vm-cmp/security/provider/none/java/java/security/Provider.java
 * vm-cmp/security/provider/none/java/java/security/CodeSource.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/crypto/SHA1_MessageDigestImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/crypto/DSAPublicKeyImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/crypto/SHA1withDSA_SignatureImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/crypto/SHA1_data.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/crypto/RandomBitsSupplier.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/crypto/DSAKeyFactoryImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/crypto/CryptoProvider.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/crypto/DSAPrivateKeyImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/crypto/SHA1Impl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/cert/.svn/text-base/X509CertImpl.java.svn-base
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/cert/X509CertPathImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/cert/X509CertImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/cert/DRLCertFactory.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/cert/X509CRLImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/cert/Cache.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/cert/X509CRLEntryImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/cert/X509CertFactoryImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/provider/ThreeIntegerSequence.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Sequence.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Integer.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1BitString.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Type.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Any.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Constants.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Boolean.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Choice.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Constructured.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Enumerated.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Exception.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Explicit.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1GeneralizedTime.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Implicit.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1OctetString.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Oid.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Primitive.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1SequenceOf.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1SetOf.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Set.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1StringType.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1Time.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1TypeCollection.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1UTCTime.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ASN1ValueCollection.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/BerInputStream.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/BerOutputStream.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/DerInputStream.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/DerOutputStream.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/BitString.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/asn1/ObjectIdentifier.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/utils/ObjectIdentifier.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/utils/AlgNameMapper.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/utils/Array.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/utils/JarUtils.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/AuthorityKeyIdentifier.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/AccessDescription.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/AlgorithmIdentifier.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/AlternativeName.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/CRLDistributionPoints.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/CertificateIssuer.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/CertificateList.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/CertificatePolicies.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/Certificate.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/EDIPartyName.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/CRLNumber.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/DistributionPointName.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/DistributionPoint.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/DNParser.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/SubjectKeyIdentifier.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/ExtendedKeyUsage.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/ExtensionValue.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/Extensions.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/Extension.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/GeneralNames.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/GeneralName.java
 * m-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/GeneralSubtrees.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/GeneralSubtree.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/InfoAccessSyntax.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/InhibitAnyPolicy.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/InvalidityDate.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/IssuingDistributionPoint.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/KeyUsage.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/NameConstraints.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/ORAssress.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/OtherName.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/PolicyConstraints.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/PolicyInformation.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/ReasonCode.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/ReasonFlags.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/SubjectPublicKeyInfo.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/TBSCertList.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/Time.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/Utils.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/Validity.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x509/X509PublicKey.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x501/AttributeTypeAndValue.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x501/AttributeValue.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x501/Name.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x501/AttributeTypeAndValueComparator.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/x501/DirectoryString.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/fortress/Services.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/fortress/Engine.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/fortress/SecurityAccess.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/Util.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/pkcs7/AuthenticatedAttributes.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/pkcs7/ContentInfo.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/pkcs7/SignedData.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/pkcs7/SignerInfo.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/pkcs8/PrivateKeyInfo.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/PrivateKeyImpl.java
 * vm-cmp/security/provider/harmony/java/org/apache/harmony/security/PublicKeyImpl.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertPathBuilder.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertificateEncodingException.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertificateException.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertificateExpiredException.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertificateNotYetValidException.java
 * vm-cmp/security/provider/any/java/java/security/cert/CertificateParsingException.java
 * vm-cmp/security/provider/any/java/java/security/Provider.java
 * vm-cmp/jar/none/java/util/jar/JarEntry.java
 * vm-cmp/jar/java/java/util/jar/JarVerifier.java
 * vm-cmp/jar/java/java/util/jar/JarEntry.java
 * vm-cmp/jar/java/org/apache/harmony/luni/util/Base64.java
 * vm-cmp/jar/java/javax/security/auth/x500/X500PrivateCredential.java
 * vm-cmp/jar/java/javax/security/auth/x500/X500Principal.java
 * vm-cmp/jar/java/javax/security/auth/DestroyFailedException.java
 * vm-cmp/jar/java/javax/security/auth/Destroyable.java
 * core-vm/java/java/sql/ParameterMetaData.java
 * core-vm/java/java/sql/Savepoint.java
 * core-vm/java/java/lang/ThreadLocal.java
 * core-vm/java/java/text/DateFormat.java
 * core-vm/java/java/text/Format.java
 * core-vm/java/java/text/AttributedString.java
 * core-vm/java/java/net/URI.java
 * core-vm/java/java/net/URLConnection.java
 * core-vm/java/java/net/UTIEncoderDecoder.java
 * core-vm/java/java/net/URL.java
 * core-vm/java/java/net/URLStreamHandler.java
 * core-vm/java/java/net/HttpURLConnection.java
 * core-vm/java/java/io/StreamTokenizer.java
 * core-vm/java/java/io/BufferedInputStream.java
 * core-vm/java/java/math/BigDecimal.java
 * core-vm/java/java/math/Logical.java
 * core-vm/java/java/math/Elementary.java
 * core-vm/java/java/math/BigInteger.java
 * core-vm/java/java/math/Primality.java
 * core-vm/java/java/math/Conversion.java
 * core-vm/java/java/math/BitLevel.java
 * core-vm/java/java/math/Division.java
 * core-vm/java/java/math/Multiplication.java
 * core-vm/java/java/util/zip/InflaterInputStream.java
 * core-vm/java/java/util/zip/ZipConstants.java
 * core-vm/java/java/util/GregorianCalendar.java
 * core-vm/java/java/util/Arrays.java
 * core-vm/java/java/util/ArrayList.java
 * core-vm/java/java/util/Collections.java
 * core-vm/java/java/util/AbstractCollection.java
 * core-vm/java/java/util/AbstractSequentialList.java
 * core-vm/java/java/util/AbstractList.java
 * core-vm/java/java/util/Hashtable.java
 * core-vm/java/java/util/AbstractMap.java
 * core-vm/java/java/util/Calendar.java
 * core-vm/java/java/util/LinkedHashSet.java
 * core-vm/java/java/util/HashSet.java
 * core-vm/java/java/util/LinkedHashMap.java
 * core-vm/java/java/util/AbstractSet.java
 * core-vm/java/java/util/HashMap.java
 * core-vm/java/java/util/IdentityHashMap.java
 * core-vm/java/java/util/MapEntry.java
 * core-vm/java/java/util/jar/JarInputStream.java
 * core-vm/java/java/util/jar/Attributes.java
 * core-vm/java/java/util/jar/Manifest.java
 * core-vm/java/java/util/jar/InitManifest.java
 * core-vm/java/java/util/jar/JarFile.java
 * core-vm/java/org/apache/harmony/archive/util/Util.java
 * core-vm/java/org/apache/harmony/luni/util/TwoKeyHashMap.java
 * core-vm/java/org/apache/harmony/luni/util/Util.java
 * core-vm/java/org/apache/harmony/luni/util/URLUtil.java
 * core-vm/java/org/apache/harmony/luni/util/PriviAction.java
 * core-vm/java/org/apache/harmony/luni/internal/net/www/MimeTable.java
Refer to the copyright header of those files for more information.

The BDF font files contained in directory vm-cmp/awt/rudolph/resource/font/
are copyright Adobe Systems Incorporated and Digital Equipment Corporation.
See the "X Consortium License" below.

The tests contained in directory tool/mauve/java are copyright various partiues,
and are covered by GPL v2.

`<<<<<<<<<<<<< Begin Mika BSD License <<<<<<<<<<<<<<<<<<<<<<<<`

`Parts copyright (c) 1999, 2000, 2001, 2002 by Punch Telematix. All rights reserved.`  
`Parts copyright (c) 2003, 2004, 2005, 2006, 2007 by Chris Gray, /k/ Embedded Java Solutions.`  
`All rights reserved.`

`Redistribution and use in source and binary forms, with or without`  
`modification, are permitted provided that the following conditions`  
`are met:`  
`1. Redistributions of source code must retain the above copyright`  
   `notice, this list of conditions and the following disclaimer.`  
`2. Redistributions in binary form must reproduce the above copyright`  
   `notice, this list of conditions and the following disclaimer in the`  
   `documentation and/or other materials provided with the distribution.`  
`3. Neither the name of Punch Telematix or of /k/ Embedded Java Solutions`  
   `nor the names of other contributors may be used to endorse or promote`  
   `products derived from this software without specific prior written`  
   `permission.`  

`THIS SOFTWARE IS PROVIDED ``AS IS'' AND ANY EXPRESS OR IMPLIED WARRANTIES,`  
`INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND`  
`FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.  IN NO EVENT SHALL PUNCH`  
`TELEMATIX, /K/ EMBEDDED SOLUTIONS OR OTHER CONTRIBUTORS BE LIABLE FOR ANY`  
`DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES`  
`(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;`  
`LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON`  
`ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT`  
`(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS`  
`SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.`  

`>>>>>>>>>>>>> End Mika BSD License >>>>>>>>>>>>>>>>>>>>>>>>>>`  

`<<<<<<<<<<<<< Begin X Consortium License <<<<<<<<<<<<<<<<<<<<`  

`COMMENT $XConsortium: timBI10.bdf,v 1.14 95/01/26 18:06:13 gildea Exp $`  
`COMMENT`  
`COMMENT +`  
`COMMENT  Copyright 1984-1989, 1994 Adobe Systems Incorporated.`  
`COMMENT  Copyright 1988, 1994 Digital Equipment Corporation.`  
`COMMENT`  
`COMMENT  Adobe is a trademark of Adobe Systems Incorporated which may be`  
`COMMENT  registered in certain jurisdictions.`  
`COMMENT  Permission to use these trademarks is hereby granted only in`  
`COMMENT  association with the images described in this file.`  
`COMMENT`  
`COMMENT  Permission to use, copy, modify, distribute and sell this software`  
`COMMENT  and its documentation for any purpose and without fee is hereby`  
`COMMENT  granted, provided that the above copyright notices appear in all`   
`COMMENT  copies and that both those copyright notices and this permission`  
`COMMENT  notice appear in supporting documentation, and that the names of`  
`COMMENT  Adobe Systems and Digital Equipment Corporation not be used in`  
`COMMENT  advertising or publicity pertaining to distribution of the software`  
`COMMENT  without specific, written prior permission.  Adobe Systems and`  
`COMMENT  Digital Equipment Corporation make no representations about the`  
`COMMENT  suitability of this software for any purpose.  It is provided "as`  
`COMMENT  is" without express or implied warranty.`  

`<<<<<<<<<<<<< End X Consortium License <<<<<<<<<<<<<<<<<<<<`
