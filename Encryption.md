### Usage 

```

	private static final String MOCKAAD = "MOCKAAD";

	@Autowired
	private CryptoCoreSpec<byte[], byte[], SecretKey, PublicKey, PrivateKey, String> cryptoCore;

	private KeyPair rsaPair;

	private byte[] data;

       // initailization 


	KeyPairGenerator generator = KeyPairGenerator.getInstance("RSA");
	SecureRandom random = new SecureRandom();
	generator.initialize(2048, random);
	rsaPair = generator.generateKeyPair();
	data = "test".getBytes();



	private SecretKeySpec setSymmetricUp(int length, String algo) throws NoSuchAlgorithmException {
		SecureRandom random = new SecureRandom();
		byte[] keyBytes = new byte[length];
		random.nextBytes(keyBytes);
		return new SecretKeySpec(keyBytes, algo);
	}

 // Generate Asymmetric Public Key 

cryptoCore.asymmetricEncrypt(rsaPair.getPublic(), data);

// AES Key

cryptoCore.symmetricEncrypt(setSymmetricUp(32, "AES"), data,MOCKAAD.getBytes())

// AES Symmetric Salt Encrypt
		SecureRandom random = new SecureRandom();
		byte[] keyBytes = new byte[16];
		random.nextBytes(keyBytes);
cryptoCore.symmetricEncrypt(setSymmetricUp(32, "AES"), data,keyBytes,MOCKAAD.getBytes();


```