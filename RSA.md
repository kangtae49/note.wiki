```

import java.security.*;
import java.security.spec.PKCS8EncodedKeySpec;
import java.security.spec.X509EncodedKeySpec;
import java.util.Arrays;

import javax.crypto.*;

import org.apache.commons.codec.binary.Base64;

public class TestOAEP {

//    private static Provider cp = Security.getProvider("SunJCE");;

	private static PrivateKey privateKey;

	private static PublicKey publicKey;
	
	


//	private static Random random = new Random();

	public static void main(String[] args) throws Exception {
		String priStr = "MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQCPSR5xv0XIfDuIJXR4Jq6w3/7KgyMyeIMeM0QlDtTLIEe2Qc3MkoxHdKAKtHf0Pxt7O67knVuPINZphdOYvFniP04PbEYhwaFXt+JABWfhUzKfkyYbjjQbfchRFyNkTrTiEXABHbQDOnfFx/pf2Hbi7x2d6tt8FYYhGfLXT7Z75r6k5Ow0snHSmGrSnqwbmwCUnsKd2ztMogE5VYhTT72uTiO+wLmLio/SRQiKdIl5i6De2jUvc21tIN3I8ldC7XOJkOQQho7xg5duIttHrgcqcOw5mNzUyoUa6dlVSk8jucbLe4jO47D1quv6sOIC6JZPR0NAL2rW/VRuoEPl/Uo3AgMBAAECggEAaAIXi1HggctMG2O0y5Kos9Oky7OtVPGNm9py2MOPS3M/GtlhXeHy2duaYKrnd/BnLmkAZwqib57ShP6Tvgba6BQzwZZCwjYfu+DK5tYFtdYCpTrXKqFqyZngUpyNID7RplgqCWVaSg2i63piEDi887XGtd7JO6UUG+sOD6TZPc4B5K+asrCT+qR5S0lSrJp+L7l04ZCY6dBov/PDfDHFsGq3W16Rze5DkSaVY5POD+S+NppL3+xRiFhq5gCzOqa5o5tSGmoJpbCgu7+Sjs+z+8k9NERDSgidrmkAuVn7TKiD6xocAeeb1DLPpq0DV9UQtRplbuD2sAx9CUgdg6mmIQKBgQDn63hRnB/vHDtvWICVNDUA3IHJm/lifl+UMSOG6E0KujxfAN8QtnjZi4FMfEdxFFZWX1sRjYwB42roF/CS4vCBCwGN1ZZexJ5DprdEBWyPpBd+9kmXDokiIJ4g9DKpj2xGPwYZI8tT9IY0cfT9dv/d1bBXNq8N3lPLadAqTFgf5QKBgQCeKbandKwL9i7lptU8xys4TBRshGdKS6MVA2R2ux7uF9IZFoif6wvOWEZLDsA7ssqqPvYNjp3GOGY79VoOnnyns/r/PL7fm5aIIFxstklJfClKfdQ3Ce5uBoH388XC3GnTh9dnCWC+UjyGUcE93zAo+dIESgr0uBHBNjUJ2EnH6wKBgQDU+hCMIWvSEYMjRYsPedoS6Gzn0Cy8noD3fgi6Iypc55n5RLuUhX2Fie87ZgXVem+u8fKXs/0W3tmWOiXbPjzOxGSw86wba0RLrBYwiSqg3ngVR+dcqSSWCo4shRThUayE9euLuqtGdg+oqd3pxhZCibJe5QDtI3agHpPjxChJYQKBgFJWmPZYcPDROtznm39GmKN4R/GuhC9TbRUVbQm6pIGC+SeCaaIHNWA46G9OwJjTnVo/6MxqAI0e82oncrjFnVOZCQQzVZMHZrh7UGJwC3ssHjrfgskcbHnu/V5eFAg7wwQSZfsIEMtD+KpciWNye5n5ZHJDMazw3p1dYQM9DDv9AoGBAMVUj6pKP+lIZShlgZaUi2Mw51+07itNEdhk1+5+lR7x9HtpnfTt14/OEStfXc6NTDP4lYh8cpsUi0lFF2os+ixB7wkrOIveHW5S9dyC1Xqa8vtzwGpuY8lyTZHpRz5yvWmtRDMz2/rItuDdev4PeD13EouXnVUMS7SxYfkADBR4";
		String pubStr = "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAj0kecb9FyHw7iCV0eCausN/+yoMjMniDHjNEJQ7UyyBHtkHNzJKMR3SgCrR39D8bezuu5J1bjyDWaYXTmLxZ4j9OD2xGIcGhV7fiQAVn4VMyn5MmG440G33IURcjZE604hFwAR20Azp3xcf6X9h24u8dnerbfBWGIRny10+2e+a+pOTsNLJx0phq0p6sG5sAlJ7Cnds7TKIBOVWIU0+9rk4jvsC5i4qP0kUIinSJeYug3to1L3NtbSDdyPJXQu1ziZDkEIaO8YOXbiLbR64HKnDsOZjc1MqFGunZVUpPI7nGy3uIzuOw9arr+rDiAuiWT0dDQC9q1v1UbqBD5f1KNwIDAQAB";
//    	Provider cp = Security.getProvider("SunJCE");
//    	Provider kfp = Security.getProvider("SunRsaSign");
		Provider cp = null;
		Provider kfp = null;
		SecureRandom random = new SecureRandom();

//        KeyPairGenerator kpg = KeyPairGenerator.getInstance("RSA", kfp);
		
//		KeyPairGenerator kpg = KeyPairGenerator.getInstance("RSA");
//		kpg.initialize(2048, random);
//		KeyPair kp = kpg.generateKeyPair();
//		privateKey = kp.getPrivate();
//		publicKey = kp.getPublic();
//		
//		System.out.println(privateKey.getAlgorithm());
//		System.out.println(privateKey.getFormat());
//		System.out.println(Base64.encodeBase64String(privateKey.getEncoded()));
//		
//		System.out.println(publicKey.getAlgorithm());
//		System.out.println(publicKey.getFormat());
//		System.out.println(Base64.encodeBase64String(publicKey.getEncoded()));
		
		
		KeyFactory kf = KeyFactory.getInstance("RSA");
        byte[] encodedPv = Base64.decodeBase64(priStr);
        PKCS8EncodedKeySpec keySpecPv = new PKCS8EncodedKeySpec(encodedPv);
        privateKey = kf.generatePrivate(keySpecPv);

        byte[] encodedPb = Base64.decodeBase64(pubStr);
        X509EncodedKeySpec keySpecPb = new X509EncodedKeySpec(encodedPb);
        publicKey = kf.generatePublic(keySpecPb);
		

		Cipher.getInstance("RSA/ECB/OAEPwithSHA-256andMGF1Padding");

		Cipher c = Cipher.getInstance("RSA/ECB/OAEPwith" + "SHA-256" + "andMGF1Padding");
//        Cipher c = Cipher.getInstance("RSA/ECB/OAEPwith" + "SHA-256" + "andMGF1Padding", cp);
		c.init(Cipher.ENCRYPT_MODE, publicKey);
		byte[] data = (new String("abc")).getBytes();
		byte[] enc = c.doFinal(data);
		c.init(Cipher.DECRYPT_MODE, privateKey);
		byte[] dec = c.doFinal(enc);
		if (Arrays.equals(data, dec) == false) {
			throw new Exception("Data does not match");
		}

		System.out.println(new String(dec));

	}
}
```