* Problem Mongodb on raspberry

   The last version of mongodb running on raspberry is 2.4.6, because of raspberry is a 32-bit OS on ARM cpu.
   Raspberry Pi-2 has ARM7 but Raspian OS is compiled for ARM6.

   So you can use the version compiled from by meteor/4commercial and modify scripts (see belowe).

* Clone meteor
    git clone -b "release-1.5.2.2" https://github.com/meteor/meteor.git

* Modifify scripts



diff --git a/meteor b/meteor
index 1e608a0..6187e6c 100755
--- a/meteor
+++ b/meteor
@@ -21,7 +21,7 @@ if [ "$UNAME" = "Darwin" ] ; then
     ARCH="x86_64"
 elif [ "$UNAME" = "Linux" ] ; then
     ARCH="$(uname -m)"
-    if [ "$ARCH" != "i686" -a "$ARCH" != "x86_64" ] ; then
+    if [ "$ARCH" != "i686" -a "$ARCH" != "x86_64" -a "$ARCH" != "armv6l" ] ; then
         echo "Unsupported architecture: $ARCH"
         echo "Meteor only supports i686 and x86_64 for now."
         exit 1
diff --git a/scripts/build-dev-bundle-common.sh b/scripts/build-dev-bundle-common.sh
index 2fb80fe..43740ab 100644
--- a/scripts/build-dev-bundle-common.sh
+++ b/scripts/build-dev-bundle-common.sh
@@ -13,7 +13,7 @@ NPM_VERSION=4.6.1
 NODE_BUILD_NUMBER=111
 
 if [ "$UNAME" == "Linux" ] ; then
-    if [ "$ARCH" != "i686" -a "$ARCH" != "x86_64" ] ; then
+    if [ "$ARCH" != "i686" -a "$ARCH" != "x86_64" -a "$ARCH" != "armv6l" ] ; then
         echo "Unsupported architecture: $ARCH"
         echo "Meteor only supports i686 and x86_64 for now."
         exit 1
@@ -62,6 +62,9 @@ then
     elif [ "$ARCH" == "x86_64" ]
     then
         NODE_TGZ="node-v${NODE_VERSION}-linux-x64.tar.gz"
+    elif [ "$ARCH" == "armv6l" ]
+    then
+        NODE_TGZ="node-v${NODE_VERSION}-linux-armv6l.tar.gz"
     else
         echo "Unknown architecture: $UNAME $ARCH"
         exit 1
diff --git a/scripts/generate-dev-bundle.sh b/scripts/generate-dev-bundle.sh
index 85a95af..4a94720 100755
--- a/scripts/generate-dev-bundle.sh
+++ b/scripts/generate-dev-bundle.sh
@@ -42,20 +42,31 @@ downloadOfficialNode() {
 }
 
 # Try each strategy in the following order:
-extractNodeFromTarGz || downloadNodeFromS3 || downloadOfficialNode
-
-# Download Mongo from mongodb.com
-MONGO_NAME="mongodb-${OS}-${ARCH}-${MONGO_VERSION}"
-MONGO_TGZ="${MONGO_NAME}.tgz"
-MONGO_URL="http://fastdl.mongodb.org/${OS}/${MONGO_TGZ}"
-echo "Downloading Mongo from ${MONGO_URL}"
-curl "${MONGO_URL}" | tar zx
-
-# Put Mongo binaries in the right spot (mongodb/bin)
-mkdir -p mongodb/bin
-mv "${MONGO_NAME}/bin/mongod" mongodb/bin
-mv "${MONGO_NAME}/bin/mongo" mongodb/bin
-rm -rf "${MONGO_NAME}"
+extractNodeFromTarGz || downloadOfficialNode || downloadNodeFromS3
+
+if [ "$ARCH" == "armv6l" ] ; then
+    # Download Mongo from 4commerce-technologies-ag / meteor-universal
+    MONGO_VERSION=2.6.7
+    MONGO_NAME="mongo_Linux_${ARCH}_v${MONGO_VERSION}"
+    MONGO_TGZ="${MONGO_NAME}.tar.gz"
+    MONGO_URL="https://bintray.com/4commerce-technologies-ag/meteor-universal/download_file?file_path=arm_dev_bundles%2F${MONGO_TGZ}"
+    echo "Downloading Mongo from ${MONGO_URL}"
+    curl -L "${MONGO_URL}" | tar zx
+else
+    # Download Mongo from mongodb.com
+    MONGO_NAME="mongodb-${OS}-${ARCH}-${MONGO_VERSION}"
+    MONGO_TGZ="${MONGO_NAME}.tgz"
+    MONGO_URL="http://fastdl.mongodb.org/${OS}/${MONGO_TGZ}"
+    echo "Downloading Mongo from ${MONGO_URL}"
+    curl "${MONGO_URL}" | tar zx
+    # Put Mongo binaries in the right spot (mongodb/bin)
+    mkdir -p mongodb/bin
+    mv "${MONGO_NAME}/bin/mongod" mongodb/bin
+    mv "${MONGO_NAME}/bin/mongo" mongodb/bin
+    rm -rf "${MONGO_NAME}"
+fi
+
+
 
 # export path so we use the downloaded node and npm
 export PATH="$DIR/bin:$PATH"
diff --git a/tools/isobuild/bundler.js b/tools/isobuild/bundler.js
index 2dea5b3..def873c 100644
--- a/tools/isobuild/bundler.js
+++ b/tools/isobuild/bundler.js
@@ -2516,6 +2516,7 @@ class ServerTarget extends JsImageTarget {
     var archToPlatform = {
       'os.linux.x86_32': 'Linux_i686',
       'os.linux.x86_64': 'Linux_x86_64',
+      'os.linux.armv6l': 'Linux_armv6l',
       'os.osx.x86_64': 'Darwin_x86_64',
       'os.windows.x86_32': 'Windows_x86_32'
     };
diff --git a/tools/utils/archinfo.js b/tools/utils/archinfo.js
index d14a26f..31c9fe0 100644
--- a/tools/utils/archinfo.js
+++ b/tools/utils/archinfo.js
@@ -155,6 +155,8 @@ var host = function () {
         _host = "os.linux.x86_32";
       } else if (_.contains(["x86_64", "amd64", "ia64"], machine)) {
         _host = "os.linux.x86_64";
+      } else if (_.contains(["armv6l"], machine)) {
+        _host = "os.linux.armv6l";
       } else {
         throw new Error("Unsupported architecture: " + machine);
       }
