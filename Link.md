After building the SDK from source, link to the resulting static library **GameAnalytics.lib** (Windows) or **GameAnalytics.a** (Mac) inside your own project where you want to use SDK.

For Mac OS X and Windows 32-bit and 64-bit you also need to link to the following dependencies:<br>
**Windows 32-bit**:
- VC120:
  - source/dependencies/boost/boost_1_60_0/stage/win32/lib/libboost_filesystem-vc120-mt-1_60.lib
  - source/dependencies/boost/boost_1_60_0/stage/win32/lib/libboost_system-vc120-mt-1_60.lib
  - source/dependencies/curl/lib/win32/vc120_x86_release/libcurl.lib
  - source/dependencies/openssl/1.0.2h/libs/win32/vc120_x86_release/libeay32.lib
  - source/dependencies/openssl/1.0.2h/libs/win32/vc120_x86_release/ssleay32.lib
- VC140:
  - source/dependencies/boost/boost_1_60_0/stage/win32/lib/libboost_filesystem-vc140-mt-1_60.lib
  - source/dependencies/boost/boost_1_60_0/stage/win32/lib/libboost_system-vc140-mt-1_60.lib
  - source/dependencies/curl/lib/win32/vc140_x86_release/libcurl.lib
  - source/dependencies/openssl/1.0.2h/libs/win32/vc140_x86_release/libeay32.lib
  - source/dependencies/openssl/1.0.2h/libs/win32/vc140_x86_release/ssleay32.lib

**Windows 64-bit**:
- VC120:
  - source/dependencies/boost/boost_1_60_0/stage/win64/lib/libboost_filesystem-vc120-mt-1_60.lib
  - source/dependencies/boost/boost_1_60_0/stage/win64/lib/libboost_system-vc120-mt-1_60.lib
  - source/dependencies/curl/lib/win64/vc120_x64_release/libcurl.lib
  - source/dependencies/openssl/1.0.2h/libs/win64/vc120_x64_release/libeay32.lib
  - source/dependencies/openssl/1.0.2h/libs/win64/vc120_x64_release/ssleay32.lib
- VC140:
  - source/dependencies/boost/boost_1_60_0/stage/win64/lib/libboost_filesystem-vc140-mt-1_60.lib
  - source/dependencies/boost/boost_1_60_0/stage/win64/lib/libboost_system-vc140-mt-1_60.lib
  - source/dependencies/curl/lib/win64/vc140_x64_release/libcurl.lib
  - source/dependencies/openssl/1.0.2h/libs/win64/vc140_x64_release/libeay32.lib
  - source/dependencies/openssl/1.0.2h/libs/win64/vc140_x64_release/ssleay32.lib

**OSX**:
- source/dependencies/boost/boost_1_60_0/stage/osx/libboost_filesystem-mt.a
- source/dependencies/boost/boost_1_60_0/stage/osx/libboost_system-mt.a
- source/dependencies/curl/lib/osx/libcurl.a
- source/dependencies/openssl/1.0.2h/libs/osx/libcrypto.a
- source/dependencies/openssl/1.0.2h/libs/osx/libssl.a

<br><br>
[**NEXT &nbsp;→**](Include header)