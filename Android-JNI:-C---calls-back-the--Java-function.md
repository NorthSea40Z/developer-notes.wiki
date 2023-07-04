```
// https://skyyen999.gitbooks.io/-study-design-pattern-in-java/content/singleton.html
// https://www.jianshu.com/p/e576c7e1c403

// Java:
public class ZsdkJniCallback {
    private static ZsdkJniCallback instance = new ZsdkJniCallback();
    private ZsdkJniCallback() {
        registerCallbackToJNI();
    }

    private boolean write(byte[] data) {
        // todo: implemented by App Team
        return false;
    }

    private byte[] read() {
        // todo: implemented by App Team
        return new byte[0];
    }

    native void registerCallbackToJNI();
}

// C++:
JNIEnv *mEnv;
jobject mJobj;
jmethodID mWrite;
jmethodID mRead;

JNIEXPORT void JNICALL Java_com_idtech_ZsdkJniCallback_registerCallbackToJNI(JNIEnv *env, jobject thiz) {
    mEnv = env;
    mJobj = thiz;
 
    // find Java class
    jcalss jSdkClass =(*env)->GetObjectClass(env,thiz);
    if (jSdkClass == 0) {
        LOG("Unable to find class");
        return;
    }
    // find method ID
    mWrite = (*env)->GetMethodID(env, jSdkClass, "write", "([B)Z");

    mRead = (*env)->GetMethodID(env, jSdkClass, "read", "()[B");
                                                 
    // call the method
    jint ret = (*env)->CallIntMethod(env, thiz, javaCallback,1,1);
     
    return ;
}

void main() {
    // Call write
    // https://stackoverflow.com/questions/51956276/android-calling-java-method-with-byte-parameter-from-c
    jbyteArray arr = (*mEnv)->NewByteArray(numBytes)
    (*mEnv)->SetByteArrayRegion(arr, 0, size, (jbyte *)cArray.data());
    jboolean result = (*mEnv)->callbooleanmethod(mEnv, mJobj, mWrite, arr);
    (*mEnv)->DeleteLocalRef(arr)

    // Call reaed
    // https://stackoverflow.com/questions/54413047/how-to-i-call-string-getbytes-in-jni-i-want-to-get-byte-array-in-jni-but-the
    jbyteArrat jdata = (*mEnv)->callObjectMethod(mEnv, mJobj, mReaed);
    jsize num_bytes = (*mEnv)->GetArrayLength(mEnv, jdata);
    jbyte* elements = (*mEnv)->GetByteArrayElements(mEnv, jdata, NULL);
    for (int i=0; i<num_bytes; i++) {
        uint8_t cByte = elements[i];
        // ...
    }
    (*mEnv)->ReleaseByteArrayElements(mEnv, jdata, elements, JNI_ABORT)
}
```