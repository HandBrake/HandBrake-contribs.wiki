## Validating checksums

The following instructions have been tested on macOS and Ubuntu Linux, and assume you have downloaded the files to the `Downloads` folder in your home directory.

Open a terminal (`/Applications/Utilities/Terminal.app` on macOS) and run the following commands:

```
cd ~/Downloads
shasum -a 1 HandBrake-* && shasum -a 256 HandBrake-*
```

The SHA256 for each file used in a HandBrake release will be printed below. 

**If the hashes for any files do not match those listed here and on our website, the files may be corrupt or tampered with. You should delete any files with non-matching hashes, then download again.**

## Contribs for each HandBrake release

### Version: 1.3.0
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [AMF-1.4.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/AMF-1.4.9.tar.gz)   | 77066 KB | d10f75612da5bcbc26325adecc5d398dcddf216c0dae3406d9a29b9d0b44b112 |
| [bzip2-1.0.8.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.8.tar.gz)   | 791 KB | ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269 |
| [fdk-aac-2.0.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-2.0.1.tar.gz)   | 2430 KB | a4142815d8d52d0e798212a5adea54ecf42bcd4eec8092b37a8cb615ace91dc6 |
| [ffmpeg-4.2.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/ffmpeg-4.2.1.tar.bz2)   | 10696 KB | 682a9fa3f6864d7f0dbf224f86b129e337bc60286e0d00dffcd710998d521624 |
| [freetype-2.10.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.10.1.tar.gz)   | 3396 KB | 3a60d391fd579440561bf0e7f31af2222bc610ad6ce4d9d7bd2165bca8669110 |
| [fribidi-1.0.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-1.0.7.tar.gz)   | 2038 KB | 4352e95aa26bc0c4a45a224d606df0aba5f17f8cadcbcde36dd976e585a320e8 |
| [harfbuzz-2.6.4.tar.xz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-2.6.4.tar.xz)   | 5827 KB | 9413b8d96132d699687ef914ebb8c50440efc87b3f775d25856d7ec347c03c12 |
| [jansson-2.12.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.12.tar.bz2)   | 395 KB | 645d72cc5dbebd4df608d33988e55aa42a7661039e19a379fcbe5c79d1aee1d2 |
| [lame-3.100.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.100.tar.gz)   | 1488 KB | ddfe36cab873794038ae2c1210557ad34857a4b6bdc515785d1da9e175b1da1e |
| [libass-0.14.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.14.0.tar.gz)   | 485 KB | 8d5a5c920b90b70a108007ffcd2289ac652c0e03fc88e6eecefa37df0f2e7fdf |
| [libbluray-1.1.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-1.1.2.tar.bz2)   | 728 KB | a3dd452239b100dc9da0d01b30e1692693e2a332a7d29917bf84bb10ea7c0b42 |
| [dav1d-0.5.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/dav1d-0.5.1.tar.bz2)   | 535 KB | 0214d201a338e8418f805b68f9ad277e33d79c18594dee6eaf6dcd74db2674a9 |
| [libdvdnav-6.0.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-6.0.1.tar.bz2)   | 369 KB | e566a396f1950017088bfd760395b0565db44234195ada5413366c9d23926733 |
| [libdvdread-6.0.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-6.0.2.tar.bz2)   | 395 KB | f91401af213b219cdde24b46c50a57f29301feb7f965678f1d7ed4632cc6feb0 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.16.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.16.tar.gz)   | 5045 KB | e6a1b1b589654277ee790cce3734f07876ac4ccfaecbee8afa0b649cf529cc04 |
| [mfx_dispatch-c200d83.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-c200d83.tar.gz)   | 123 KB | ec1da009e7c77fcc3e45ff665b30c9390437cd920f2951ccabf3d79e8d5703a9 |
| [libogg-1.3.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.4.tar.gz)   | 575 KB | fe5670640bd49e828d64d2879c31cb4dde9758681bb664f9bdbf159a01b0c76e |
| [opus-1.3.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.3.1.tar.gz)   | 1015 KB | 65b58e1e25b2a114157014736a3d9dfeaad8d41be1c8179866f144a2fb44ff9d |
| [speex-1.2.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/speex-1.2.0.tar.gz)   | 1022 KB | eaae8af0ac742dc7d542c9439ac72f1f385ce838392dc849cae4536af9210094 |
| [libtheora-1.1.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.1.tar.bz2)   | 1858 KB | b6ae1ee2fa3d42ac489287d3ec34c5885730b1296f0801ae577a35193d3affbc |
| [libvorbis-1.3.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-1.3.6.tar.gz)   | 1596 KB | 6ed40e0241089a42c48604dc00e362beee00036af2d8b3f46338031c9e0351cb |
| [libvpx-1.8.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.8.1.tar.gz)   | 2854 KB | df19b8f24758e90640e1ab228ab4a4676ec3df19d23e4593375e6f3847dee03e |
| [libxml2-2.9.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.9.9.tar.gz)   | 5348 KB | 94fb70890143e3c6549f265cee93ec064c80a84c42ad0f23e85ee1fd6540a871 |
| [nv-codec-headers-9.0.18.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/nv-codec-headers-9.0.18.1.tar.gz)   | 57 KB | 6181a5dac66a6990aa3baf10a77ae677f372b9068be9ef73abfd37b73fb4c745 |
| [x264-snapshot-20180925-2245.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20180925-2245.tar.bz2)   | 752 KB | 207c668e5b149dae04648b74f1008ab457e57ea89ea96712eebe52a79884ca7c |
| [x265_3.2.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_3.2.1.tar.gz)   | 1392 KB | fb9badcf92364fd3567f8b5aa0e5e952aeea7a39a2b864387cec31e3b58cbbcc |
| [x265_3.2.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_3.2.1.tar.gz)   | 1392 KB | fb9badcf92364fd3567f8b5aa0e5e952aeea7a39a2b864387cec31e3b58cbbcc |
| [x265_3.2.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_3.2.1.tar.gz)   | 1392 KB | fb9badcf92364fd3567f8b5aa0e5e952aeea7a39a2b864387cec31e3b58cbbcc |
| [x265_3.2.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_3.2.1.tar.gz)   | 1392 KB | fb9badcf92364fd3567f8b5aa0e5e952aeea7a39a2b864387cec31e3b58cbbcc |
| [xz-5.2.4.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/xz-5.2.4.tar.bz2)   | 1257 KB | 3313fd2a95f43d88e44264e6b015e7d03053e681860b0d5d3f9baca79c57b7bf |
| [zlib-1.2.11.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.11.tar.gz)   | 593 KB | c3e5e9fdd5004dcb542feda5ee4f0ff0744628baf8ed2dd5d66f8ca1197cb1a1 |

### Version: 1.2.2
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [AMF-1.4.7.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/AMF-1.4.7.0.tar.gz)   | 34576 KB | ea91c8627fb16eaaf66c9c12b88a9fb8969879c244f782e807d2fb78f8f323bd |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [fdk-aac-0.1.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.5.tar.gz)   | 2042 KB | 2164592a67b467e5b20fdcdaf5bd4c50685199067391c6fcad4fa5521c9b4dd7 |
| [ffmpeg-4.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/ffmpeg-4.1.tar.bz2)   | 10436 KB | b684fb43244a5c4caae652af9022ed5d85ce15210835bce054a33fb26033a1a5 |
| [freetype-2.8.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.8.1.tar.bz2)   | 1842 KB | e5435f02e02d2b87bb8e4efdcaa14b1f78c9cf3ab1ed80f94b6382fb6acc7d78 |
| [fribidi-0.19.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.gz)   | 321 KB | 3fc96fa9473bd31dcb5500bdf1aa78b337ba13eb8c301e7c28923fea982453a8 |
| [harfbuzz-1.7.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.7.2.tar.bz2)   | 1668 KB | a790585e35c1a87f0dcc23580c84b7cc2324e6f67a2946178d278c2a36c790cb |
| [jansson-2.10.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.10.tar.bz2)   | 383 KB | 241125a55f739cd713808c4e0089986b8c3da746da8b384952912ad659fa2f5a |
| [lame-3.100.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.100.tar.gz)   | 1488 KB | ddfe36cab873794038ae2c1210557ad34857a4b6bdc515785d1da9e175b1da1e |
| [libass-0.14.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.14.0.tar.gz)   | 485 KB | 8d5a5c920b90b70a108007ffcd2289ac652c0e03fc88e6eecefa37df0f2e7fdf |
| [libbluray-1.0.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-1.0.2.tar.bz2)   | 715 KB | 6d9e7c4e416f664c330d9fa5a05ad79a3fb39b95adfc3fd6910cbed503b7aeff |
| [libdvdnav-6.0.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-6.0.0.tar.bz2)   | 360 KB | f0a2711b08a021759792f8eb14bb82ff8a3c929bf88c33b64ffcddaa27935618 |
| [libdvdread-6.0.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-6.0.0.tar.bz2)   | 385 KB | b33b1953b4860545b75f6efc06e01d9849e2ea4f797652263b0b4af6dd10f935 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.15.tar.gz)   | 5140 KB | ccf536620a45458d26ba83887a983b96827001e92a13847b45e4925cc8913178 |
| [mfx_dispatch-a7d95e5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-a7d95e5.tar.gz)   | 122 KB | 9dc8bcb67f5df3dfac29a2777c1bdc9ac2bb6b0e68169af4059089f517518a6b |
| [libogg-1.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.2.tar.gz)   | 537 KB | e19ee34711d7af328cb26287f4137e70630e7261b17cbe3cd41011d73a654692 |
| [opus-1.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.3.tar.gz)   | 1008 KB | 4f3d69aefdf2dbaf9825408e452a8a414ffc60494c70633560700398820dc550 |
| [libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz)   | 3849 KB | 5fc80ce7cd961f09ac4274fe57e4cd563209d5b1c549d8ff2d82b7091835310c |
| [speex-1.2.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/speex-1.2.0.tar.gz)   | 1022 KB | eaae8af0ac742dc7d542c9439ac72f1f385ce838392dc849cae4536af9210094 |
| [libtheora-1.1.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.1.tar.bz2)   | 1858 KB | b6ae1ee2fa3d42ac489287d3ec34c5885730b1296f0801ae577a35193d3affbc |
| [libvorbis-1.3.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-1.3.5.tar.gz)   | 1600 KB | 6efbcecdd3e5dfbf090341b485da9d176eb250d893e3eb378c428a2db38301ce |
| [libvpx-1.7.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.7.0.tar.gz)   | 2616 KB | 1fec931eb5c94279ad219a5b6e0202358e94a93a90cfb1603578c326abfc1238 |
| [libxml2-2.9.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.9.4.tar.gz)   | 5248 KB | ffb911191e509b966deb55de705387f14156e1a56b21824357cdf0053233633c |
| [nv-codec-headers-8.1.24.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/nv-codec-headers-8.1.24.2.tar.gz)   | 52 KB | 2b339b2493f5b63b285dd660be05102af7d4ff2de9fcf3af94e48b5f91a3ca57 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20180925-2245.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20180925-2245.tar.bz2)   | 752 KB | 207c668e5b149dae04648b74f1008ab457e57ea89ea96712eebe52a79884ca7c |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [xz-5.2.4.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/xz-5.2.4.tar.bz2)   | 1257 KB | 3313fd2a95f43d88e44264e6b015e7d03053e681860b0d5d3f9baca79c57b7bf |
| [zlib-1.2.11.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.11.tar.gz)   | 593 KB | c3e5e9fdd5004dcb542feda5ee4f0ff0744628baf8ed2dd5d66f8ca1197cb1a1 |

### Version: 1.2.1
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [AMF-1.4.7.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/AMF-1.4.7.0.tar.gz)   | 34576 KB | ea91c8627fb16eaaf66c9c12b88a9fb8969879c244f782e807d2fb78f8f323bd |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [fdk-aac-0.1.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.5.tar.gz)   | 2042 KB | 2164592a67b467e5b20fdcdaf5bd4c50685199067391c6fcad4fa5521c9b4dd7 |
| [ffmpeg-4.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/ffmpeg-4.1.tar.bz2)   | 10436 KB | b684fb43244a5c4caae652af9022ed5d85ce15210835bce054a33fb26033a1a5 |
| [freetype-2.8.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.8.1.tar.bz2)   | 1842 KB | e5435f02e02d2b87bb8e4efdcaa14b1f78c9cf3ab1ed80f94b6382fb6acc7d78 |
| [fribidi-0.19.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.gz)   | 321 KB | 3fc96fa9473bd31dcb5500bdf1aa78b337ba13eb8c301e7c28923fea982453a8 |
| [harfbuzz-1.7.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.7.2.tar.bz2)   | 1668 KB | a790585e35c1a87f0dcc23580c84b7cc2324e6f67a2946178d278c2a36c790cb |
| [jansson-2.10.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.10.tar.bz2)   | 383 KB | 241125a55f739cd713808c4e0089986b8c3da746da8b384952912ad659fa2f5a |
| [lame-3.100.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.100.tar.gz)   | 1488 KB | ddfe36cab873794038ae2c1210557ad34857a4b6bdc515785d1da9e175b1da1e |
| [libass-0.14.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.14.0.tar.gz)   | 485 KB | 8d5a5c920b90b70a108007ffcd2289ac652c0e03fc88e6eecefa37df0f2e7fdf |
| [libbluray-1.0.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-1.0.2.tar.bz2)   | 715 KB | 6d9e7c4e416f664c330d9fa5a05ad79a3fb39b95adfc3fd6910cbed503b7aeff |
| [libdvdnav-6.0.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-6.0.0.tar.bz2)   | 360 KB | f0a2711b08a021759792f8eb14bb82ff8a3c929bf88c33b64ffcddaa27935618 |
| [libdvdread-6.0.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-6.0.0.tar.bz2)   | 385 KB | b33b1953b4860545b75f6efc06e01d9849e2ea4f797652263b0b4af6dd10f935 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.15.tar.gz)   | 5140 KB | ccf536620a45458d26ba83887a983b96827001e92a13847b45e4925cc8913178 |
| [mfx_dispatch-a7d95e5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-a7d95e5.tar.gz)   | 122 KB | 9dc8bcb67f5df3dfac29a2777c1bdc9ac2bb6b0e68169af4059089f517518a6b |
| [libogg-1.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.2.tar.gz)   | 537 KB | e19ee34711d7af328cb26287f4137e70630e7261b17cbe3cd41011d73a654692 |
| [opus-1.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.3.tar.gz)   | 1008 KB | 4f3d69aefdf2dbaf9825408e452a8a414ffc60494c70633560700398820dc550 |
| [libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz)   | 3849 KB | 5fc80ce7cd961f09ac4274fe57e4cd563209d5b1c549d8ff2d82b7091835310c |
| [speex-1.2.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/speex-1.2.0.tar.gz)   | 1022 KB | eaae8af0ac742dc7d542c9439ac72f1f385ce838392dc849cae4536af9210094 |
| [libtheora-1.1.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.1.tar.bz2)   | 1858 KB | b6ae1ee2fa3d42ac489287d3ec34c5885730b1296f0801ae577a35193d3affbc |
| [libvorbis-1.3.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-1.3.5.tar.gz)   | 1600 KB | 6efbcecdd3e5dfbf090341b485da9d176eb250d893e3eb378c428a2db38301ce |
| [libvpx-1.7.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.7.0.tar.gz)   | 2616 KB | 1fec931eb5c94279ad219a5b6e0202358e94a93a90cfb1603578c326abfc1238 |
| [libxml2-2.9.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.9.4.tar.gz)   | 5248 KB | ffb911191e509b966deb55de705387f14156e1a56b21824357cdf0053233633c |
| [nv-codec-headers-8.1.24.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/nv-codec-headers-8.1.24.2.tar.gz)   | 52 KB | 2b339b2493f5b63b285dd660be05102af7d4ff2de9fcf3af94e48b5f91a3ca57 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20180925-2245.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20180925-2245.tar.bz2)   | 752 KB | 207c668e5b149dae04648b74f1008ab457e57ea89ea96712eebe52a79884ca7c |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [xz-5.2.4.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/xz-5.2.4.tar.bz2)   | 1257 KB | 3313fd2a95f43d88e44264e6b015e7d03053e681860b0d5d3f9baca79c57b7bf |
| [zlib-1.2.11.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.11.tar.gz)   | 593 KB | c3e5e9fdd5004dcb542feda5ee4f0ff0744628baf8ed2dd5d66f8ca1197cb1a1 |

### Version: 1.2.0
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [AMF-1.4.7.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/AMF-1.4.7.0.tar.gz)   | 34576 KB | ea91c8627fb16eaaf66c9c12b88a9fb8969879c244f782e807d2fb78f8f323bd |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [fdk-aac-0.1.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.5.tar.gz)   | 2042 KB | 2164592a67b467e5b20fdcdaf5bd4c50685199067391c6fcad4fa5521c9b4dd7 |
| [ffmpeg-4.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/ffmpeg-4.1.tar.bz2)   | 10436 KB | b684fb43244a5c4caae652af9022ed5d85ce15210835bce054a33fb26033a1a5 |
| [freetype-2.8.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.8.1.tar.bz2)   | 1842 KB | e5435f02e02d2b87bb8e4efdcaa14b1f78c9cf3ab1ed80f94b6382fb6acc7d78 |
| [fribidi-0.19.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.gz)   | 321 KB | 3fc96fa9473bd31dcb5500bdf1aa78b337ba13eb8c301e7c28923fea982453a8 |
| [harfbuzz-1.7.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.7.2.tar.bz2)   | 1668 KB | a790585e35c1a87f0dcc23580c84b7cc2324e6f67a2946178d278c2a36c790cb |
| [jansson-2.10.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.10.tar.bz2)   | 383 KB | 241125a55f739cd713808c4e0089986b8c3da746da8b384952912ad659fa2f5a |
| [lame-3.100.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.100.tar.gz)   | 1488 KB | ddfe36cab873794038ae2c1210557ad34857a4b6bdc515785d1da9e175b1da1e |
| [libass-0.14.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.14.0.tar.gz)   | 485 KB | 8d5a5c920b90b70a108007ffcd2289ac652c0e03fc88e6eecefa37df0f2e7fdf |
| [libbluray-1.0.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-1.0.2.tar.bz2)   | 715 KB | 6d9e7c4e416f664c330d9fa5a05ad79a3fb39b95adfc3fd6910cbed503b7aeff |
| [libdvdnav-6.0.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-6.0.0.tar.bz2)   | 360 KB | f0a2711b08a021759792f8eb14bb82ff8a3c929bf88c33b64ffcddaa27935618 |
| [libdvdread-6.0.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-6.0.0.tar.bz2)   | 385 KB | b33b1953b4860545b75f6efc06e01d9849e2ea4f797652263b0b4af6dd10f935 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.15.tar.gz)   | 5140 KB | ccf536620a45458d26ba83887a983b96827001e92a13847b45e4925cc8913178 |
| [mfx_dispatch-5d6f1b6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-5d6f1b6.tar.gz)   | 113 KB | 45d8ae5e525a51bfcb924c91b7153b5f0899c94d87d933913e4297b2ae7a3f8e |
| [libogg-1.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.2.tar.gz)   | 537 KB | e19ee34711d7af328cb26287f4137e70630e7261b17cbe3cd41011d73a654692 |
| [opus-1.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.3.tar.gz)   | 1008 KB | 4f3d69aefdf2dbaf9825408e452a8a414ffc60494c70633560700398820dc550 |
| [libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz)   | 3849 KB | 5fc80ce7cd961f09ac4274fe57e4cd563209d5b1c549d8ff2d82b7091835310c |
| [speex-1.2.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/speex-1.2.0.tar.gz)   | 1022 KB | eaae8af0ac742dc7d542c9439ac72f1f385ce838392dc849cae4536af9210094 |
| [libtheora-1.1.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.1.tar.bz2)   | 1858 KB | b6ae1ee2fa3d42ac489287d3ec34c5885730b1296f0801ae577a35193d3affbc |
| [libvorbis-1.3.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-1.3.5.tar.gz)   | 1600 KB | 6efbcecdd3e5dfbf090341b485da9d176eb250d893e3eb378c428a2db38301ce |
| [libvpx-1.7.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.7.0.tar.gz)   | 2616 KB | 1fec931eb5c94279ad219a5b6e0202358e94a93a90cfb1603578c326abfc1238 |
| [libxml2-2.9.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.9.4.tar.gz)   | 5248 KB | ffb911191e509b966deb55de705387f14156e1a56b21824357cdf0053233633c |
| [nv-codec-headers-8.1.24.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/nv-codec-headers-8.1.24.2.tar.gz)   | 52 KB | 2b339b2493f5b63b285dd660be05102af7d4ff2de9fcf3af94e48b5f91a3ca57 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20180925-2245.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20180925-2245.tar.bz2)   | 752 KB | 207c668e5b149dae04648b74f1008ab457e57ea89ea96712eebe52a79884ca7c |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [x265_2.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.9.tar.gz)   | 1353 KB | ebae687c84a39f54b995417c52a2fdde65a4e2e7ebac5730d251471304b91024 |
| [xz-5.2.4.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/xz-5.2.4.tar.bz2)   | 1257 KB | 3313fd2a95f43d88e44264e6b015e7d03053e681860b0d5d3f9baca79c57b7bf |
| [zlib-1.2.11.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.11.tar.gz)   | 593 KB | c3e5e9fdd5004dcb542feda5ee4f0ff0744628baf8ed2dd5d66f8ca1197cb1a1 |

### Version: 1.1.2
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.gz)   | 1882 KB | 954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969 |
| [automake-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.15.tar.gz)   | 2191 KB | 7946e945a96e28152ba5a6beb0625ca715c6e32ac55f2e353ef54def0c8ed924 |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [cmake-3.9.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.9.6.tar.gz)   | 7524 KB | 7410851a783a41b521214ad987bb534a7e4a65e059651a2514e6ebfc8f46b218 |
| [fdk-aac-0.1.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.5.tar.gz)   | 2042 KB | 2164592a67b467e5b20fdcdaf5bd4c50685199067391c6fcad4fa5521c9b4dd7 |
| [libav-12.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-12.3.tar.gz)   | 7405 KB | 115b659022dd387f662e26fbc5bc0cc14ec18daa100003ffd34f4da0479b272e |
| [freetype-2.8.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.8.1.tar.bz2)   | 1842 KB | e5435f02e02d2b87bb8e4efdcaa14b1f78c9cf3ab1ed80f94b6382fb6acc7d78 |
| [fribidi-0.19.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.gz)   | 321 KB | 3fc96fa9473bd31dcb5500bdf1aa78b337ba13eb8c301e7c28923fea982453a8 |
| [harfbuzz-1.7.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.7.2.tar.bz2)   | 1668 KB | a790585e35c1a87f0dcc23580c84b7cc2324e6f67a2946178d278c2a36c790cb |
| [jansson-2.10.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.10.tar.bz2)   | 383 KB | 241125a55f739cd713808c4e0089986b8c3da746da8b384952912ad659fa2f5a |
| [lame-3.100.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.100.tar.gz)   | 1488 KB | ddfe36cab873794038ae2c1210557ad34857a4b6bdc515785d1da9e175b1da1e |
| [libass-0.14.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.14.0.tar.gz)   | 485 KB | 8d5a5c920b90b70a108007ffcd2289ac652c0e03fc88e6eecefa37df0f2e7fdf |
| [libbluray-1.0.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-1.0.2.tar.bz2)   | 715 KB | 6d9e7c4e416f664c330d9fa5a05ad79a3fb39b95adfc3fd6910cbed503b7aeff |
| [libdvdnav-6.0.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-6.0.0.tar.bz2)   | 360 KB | f0a2711b08a021759792f8eb14bb82ff8a3c929bf88c33b64ffcddaa27935618 |
| [libdvdread-6.0.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-6.0.0.tar.bz2)   | 385 KB | b33b1953b4860545b75f6efc06e01d9849e2ea4f797652263b0b4af6dd10f935 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.15.tar.gz)   | 5140 KB | ccf536620a45458d26ba83887a983b96827001e92a13847b45e4925cc8913178 |
| [mfx_dispatch-5d6f1b6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-5d6f1b6.tar.gz)   | 113 KB | 45d8ae5e525a51bfcb924c91b7153b5f0899c94d87d933913e4297b2ae7a3f8e |
| [libogg-1.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.2.tar.gz)   | 537 KB | e19ee34711d7af328cb26287f4137e70630e7261b17cbe3cd41011d73a654692 |
| [opus-1.2.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.2.1.tar.gz)   | 987 KB | cfafd339ccd9c5ef8d6ab15d7e1a412c054bf4cb4ecbbbcc78c12ef2def70732 |
| [libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz)   | 3849 KB | 5fc80ce7cd961f09ac4274fe57e4cd563209d5b1c549d8ff2d82b7091835310c |
| [libtheora-1.1.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.1.tar.bz2)   | 1858 KB | b6ae1ee2fa3d42ac489287d3ec34c5885730b1296f0801ae577a35193d3affbc |
| [libtool-2.4.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.gz)   | 2570 KB | b38de44862a987293cd3d8dfae1c409d514b6c4e794ebc93648febf9afc38918 |
| [libvorbis-1.3.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-1.3.5.tar.gz)   | 1600 KB | 6efbcecdd3e5dfbf090341b485da9d176eb250d893e3eb378c428a2db38301ce |
| [libvpx-1.7.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.7.0.tar.gz)   | 2616 KB | 1fec931eb5c94279ad219a5b6e0202358e94a93a90cfb1603578c326abfc1238 |
| [libxml2-2.9.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.9.4.tar.gz)   | 5248 KB | ffb911191e509b966deb55de705387f14156e1a56b21824357cdf0053233633c |
| [m4-1.4.17.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.17.tar.bz2)   | 1404 KB | 8e4e1f963932136ed45dcd5afb0c6e237e96a6fcdcd2a2fa6755040859500d70 |
| [pkg-config-0.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.gz)   | 1885 KB | 6b6eb31c6ec4421174578652c7e141fdaae2dabad1021f420d8713206ac1f845 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20180525-2245.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20180525-2245.tar.bz2)   | 748 KB | 656cb499bc6e6a120fbd1b0e5de086607023e3bfcf62a7178276cb2ec92b39c9 |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [yasm-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.3.0.tar.gz)   | 1457 KB | 3dce6601b495f5b3d45b59f7d2492a340ee7e84b5beca17e48f862502bd5603f |
| [zlib-1.2.11.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.11.tar.gz)   | 593 KB | c3e5e9fdd5004dcb542feda5ee4f0ff0744628baf8ed2dd5d66f8ca1197cb1a1 |

### Version: 1.1.1
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.gz)   | 1882 KB | 954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969 |
| [automake-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.15.tar.gz)   | 2191 KB | 7946e945a96e28152ba5a6beb0625ca715c6e32ac55f2e353ef54def0c8ed924 |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [cmake-3.9.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.9.6.tar.gz)   | 7524 KB | 7410851a783a41b521214ad987bb534a7e4a65e059651a2514e6ebfc8f46b218 |
| [fdk-aac-0.1.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.5.tar.gz)   | 2042 KB | 2164592a67b467e5b20fdcdaf5bd4c50685199067391c6fcad4fa5521c9b4dd7 |
| [libav-12.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-12.3.tar.gz)   | 7405 KB | 115b659022dd387f662e26fbc5bc0cc14ec18daa100003ffd34f4da0479b272e |
| [freetype-2.8.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.8.1.tar.bz2)   | 1842 KB | e5435f02e02d2b87bb8e4efdcaa14b1f78c9cf3ab1ed80f94b6382fb6acc7d78 |
| [fribidi-0.19.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.gz)   | 321 KB | 3fc96fa9473bd31dcb5500bdf1aa78b337ba13eb8c301e7c28923fea982453a8 |
| [harfbuzz-1.7.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.7.2.tar.bz2)   | 1668 KB | a790585e35c1a87f0dcc23580c84b7cc2324e6f67a2946178d278c2a36c790cb |
| [jansson-2.10.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.10.tar.bz2)   | 383 KB | 241125a55f739cd713808c4e0089986b8c3da746da8b384952912ad659fa2f5a |
| [lame-3.100.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.100.tar.gz)   | 1488 KB | ddfe36cab873794038ae2c1210557ad34857a4b6bdc515785d1da9e175b1da1e |
| [libass-0.14.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.14.0.tar.gz)   | 485 KB | 8d5a5c920b90b70a108007ffcd2289ac652c0e03fc88e6eecefa37df0f2e7fdf |
| [libbluray-1.0.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-1.0.2.tar.bz2)   | 715 KB | 6d9e7c4e416f664c330d9fa5a05ad79a3fb39b95adfc3fd6910cbed503b7aeff |
| [libdvdnav-5.0.3.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.3.tar.bz2)   | 363 KB | 5097023e3d2b36944c763f1df707ee06b19dc639b2b68fb30113a5f2cbf60b6d |
| [libdvdread-5.0.3.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.3.tar.bz2)   | 385 KB | 321cdf2dbdc83c96572bc583cd27d8c660ddb540ff16672ecb28607d018ed82b |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.15.tar.gz)   | 5140 KB | ccf536620a45458d26ba83887a983b96827001e92a13847b45e4925cc8913178 |
| [mfx_dispatch-5d6f1b6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-5d6f1b6.tar.gz)   | 113 KB | 45d8ae5e525a51bfcb924c91b7153b5f0899c94d87d933913e4297b2ae7a3f8e |
| [libogg-1.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.2.tar.gz)   | 537 KB | e19ee34711d7af328cb26287f4137e70630e7261b17cbe3cd41011d73a654692 |
| [opus-1.2.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.2.1.tar.gz)   | 987 KB | cfafd339ccd9c5ef8d6ab15d7e1a412c054bf4cb4ecbbbcc78c12ef2def70732 |
| [libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz)   | 3849 KB | 5fc80ce7cd961f09ac4274fe57e4cd563209d5b1c549d8ff2d82b7091835310c |
| [libtheora-1.1.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.1.tar.bz2)   | 1858 KB | b6ae1ee2fa3d42ac489287d3ec34c5885730b1296f0801ae577a35193d3affbc |
| [libtool-2.4.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.gz)   | 2570 KB | b38de44862a987293cd3d8dfae1c409d514b6c4e794ebc93648febf9afc38918 |
| [libvorbis-1.3.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-1.3.5.tar.gz)   | 1600 KB | 6efbcecdd3e5dfbf090341b485da9d176eb250d893e3eb378c428a2db38301ce |
| [libvpx-1.7.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.7.0.tar.gz)   | 2616 KB | 1fec931eb5c94279ad219a5b6e0202358e94a93a90cfb1603578c326abfc1238 |
| [libxml2-2.9.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.9.4.tar.gz)   | 5248 KB | ffb911191e509b966deb55de705387f14156e1a56b21824357cdf0053233633c |
| [m4-1.4.17.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.17.tar.bz2)   | 1404 KB | 8e4e1f963932136ed45dcd5afb0c6e237e96a6fcdcd2a2fa6755040859500d70 |
| [pkg-config-0.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.gz)   | 1885 KB | 6b6eb31c6ec4421174578652c7e141fdaae2dabad1021f420d8713206ac1f845 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20180525-2245.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20180525-2245.tar.bz2)   | 748 KB | 656cb499bc6e6a120fbd1b0e5de086607023e3bfcf62a7178276cb2ec92b39c9 |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [yasm-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.3.0.tar.gz)   | 1457 KB | 3dce6601b495f5b3d45b59f7d2492a340ee7e84b5beca17e48f862502bd5603f |
| [zlib-1.2.11.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.11.tar.gz)   | 593 KB | c3e5e9fdd5004dcb542feda5ee4f0ff0744628baf8ed2dd5d66f8ca1197cb1a1 |

### Version: 1.1.0
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.gz)   | 1882 KB | 954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969 |
| [automake-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.15.tar.gz)   | 2191 KB | 7946e945a96e28152ba5a6beb0625ca715c6e32ac55f2e353ef54def0c8ed924 |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [cmake-3.9.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.9.6.tar.gz)   | 7524 KB | 7410851a783a41b521214ad987bb534a7e4a65e059651a2514e6ebfc8f46b218 |
| [fdk-aac-0.1.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.5.tar.gz)   | 2042 KB | 2164592a67b467e5b20fdcdaf5bd4c50685199067391c6fcad4fa5521c9b4dd7 |
| [libav-12.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-12.3.tar.gz)   | 7405 KB | 115b659022dd387f662e26fbc5bc0cc14ec18daa100003ffd34f4da0479b272e |
| [freetype-2.8.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.8.1.tar.bz2)   | 1842 KB | e5435f02e02d2b87bb8e4efdcaa14b1f78c9cf3ab1ed80f94b6382fb6acc7d78 |
| [fribidi-0.19.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.gz)   | 321 KB | 3fc96fa9473bd31dcb5500bdf1aa78b337ba13eb8c301e7c28923fea982453a8 |
| [harfbuzz-1.7.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.7.2.tar.bz2)   | 1668 KB | a790585e35c1a87f0dcc23580c84b7cc2324e6f67a2946178d278c2a36c790cb |
| [jansson-2.10.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.10.tar.bz2)   | 383 KB | 241125a55f739cd713808c4e0089986b8c3da746da8b384952912ad659fa2f5a |
| [lame-3.100.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.100.tar.gz)   | 1488 KB | ddfe36cab873794038ae2c1210557ad34857a4b6bdc515785d1da9e175b1da1e |
| [libass-0.14.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.14.0.tar.gz)   | 485 KB | 8d5a5c920b90b70a108007ffcd2289ac652c0e03fc88e6eecefa37df0f2e7fdf |
| [libbluray-1.0.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-1.0.2.tar.bz2)   | 715 KB | 6d9e7c4e416f664c330d9fa5a05ad79a3fb39b95adfc3fd6910cbed503b7aeff |
| [libdvdnav-5.0.3.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.3.tar.bz2)   | 363 KB | 5097023e3d2b36944c763f1df707ee06b19dc639b2b68fb30113a5f2cbf60b6d |
| [libdvdread-5.0.3.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.3.tar.bz2)   | 385 KB | 321cdf2dbdc83c96572bc583cd27d8c660ddb540ff16672ecb28607d018ed82b |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.15.tar.gz)   | 5140 KB | ccf536620a45458d26ba83887a983b96827001e92a13847b45e4925cc8913178 |
| [mfx_dispatch-5d6f1b6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-5d6f1b6.tar.gz)   | 113 KB | 45d8ae5e525a51bfcb924c91b7153b5f0899c94d87d933913e4297b2ae7a3f8e |
| [libogg-1.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.2.tar.gz)   | 537 KB | e19ee34711d7af328cb26287f4137e70630e7261b17cbe3cd41011d73a654692 |
| [opus-1.2.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.2.1.tar.gz)   | 987 KB | cfafd339ccd9c5ef8d6ab15d7e1a412c054bf4cb4ecbbbcc78c12ef2def70732 |
| [libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-02ebb9f0fc4d67cb3f1ac4c2283664340510fd68.tar.gz)   | 3849 KB | 5fc80ce7cd961f09ac4274fe57e4cd563209d5b1c549d8ff2d82b7091835310c |
| [libtheora-1.1.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.1.tar.bz2)   | 1858 KB | b6ae1ee2fa3d42ac489287d3ec34c5885730b1296f0801ae577a35193d3affbc |
| [libtool-2.4.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.gz)   | 2570 KB | b38de44862a987293cd3d8dfae1c409d514b6c4e794ebc93648febf9afc38918 |
| [libvorbis-1.3.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-1.3.5.tar.gz)   | 1600 KB | 6efbcecdd3e5dfbf090341b485da9d176eb250d893e3eb378c428a2db38301ce |
| [libvpx-1.6.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.6.1.tar.bz2)   | 1913 KB | 1c2c0c2a97fba9474943be34ee39337dee756780fc12870ba1dc68372586a819 |
| [libxml2-2.9.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.9.4.tar.gz)   | 5248 KB | ffb911191e509b966deb55de705387f14156e1a56b21824357cdf0053233633c |
| [m4-1.4.17.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.17.tar.bz2)   | 1404 KB | 8e4e1f963932136ed45dcd5afb0c6e237e96a6fcdcd2a2fa6755040859500d70 |
| [pkg-config-0.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.gz)   | 1885 KB | 6b6eb31c6ec4421174578652c7e141fdaae2dabad1021f420d8713206ac1f845 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20171225-2245.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20171225-2245.tar.bz2)   | 747 KB | ea39f32ccb3bd3aeaccd663c8d210117be5d9cfbe89e1a8b5f631e0f7ed74954 |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [x265_2.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.6.tar.gz)   | 1242 KB | 1bf0036415996af841884802161065b9e6be74f5f6808ac04831363e2549cdbf |
| [yasm-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.3.0.tar.gz)   | 1457 KB | 3dce6601b495f5b3d45b59f7d2492a340ee7e84b5beca17e48f862502bd5603f |
| [zlib-1.2.11.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.11.tar.gz)   | 593 KB | c3e5e9fdd5004dcb542feda5ee4f0ff0744628baf8ed2dd5d66f8ca1197cb1a1 |

### Version: 1.0.7
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.gz)   | 1882 KB | 954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969 |
| [automake-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.15.tar.gz)   | 2191 KB | 7946e945a96e28152ba5a6beb0625ca715c6e32ac55f2e353ef54def0c8ed924 |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [cmake-3.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.3.2.tar.gz)   | 6424 KB | e75a178d6ebf182b048ebfe6e0657c49f0dc109779170bad7ffcb17463f2fc22 |
| [fdk-aac-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.4.tar.gz)   | 1939 KB | 5910fe788677ca13532e3f47b7afaa01d72334d46a2d5e1d1f080f1173ff15ab |
| [libav-12.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-12.tar.gz)   | 7401 KB | ca5cb22ba660f0bdc47817fdb9d99059a71f9eb0776c68cf8bef769a5ccc7534 |
| [fontconfig-2.12.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.12.1.tar.bz2)   | 1571 KB | b449a3e10c47e1d1c7a6ec6e2016cca73d3bd68fbbd4f0ae5cc6b573f7d6c7f3 |
| [freetype-2.6.5.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.6.5.tar.bz2)   | 1737 KB | e20a6e1400798fd5e3d831dd821b61c35b1f9a6465d6b18a53a9df4cf441acf0 |
| [fribidi-0.19.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.bz2)   | 633 KB | 08222a6212bbc2276a2d55c3bf370109ae4a35b689acbc66571ad2a670595a8e |
| [harfbuzz-1.3.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.3.0.tar.bz2)   | 1319 KB | b04be31633efee2cae1d62d46434587302554fa837224845a62565ec68a0334d |
| [jansson-2.6.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.6.tar.bz2)   | 311 KB | d2cc63ee7f6dcda6c9a8f0b558f94b8f25f048706b7cbd6a79d3e877b738cd4d |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235e84dfe4760ad3f352590a64b7bda1502a386c97d06229df356426e37686 |
| [libass-0.13.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.13.2.tar.gz)   | 474 KB | 8baccf663553b62977b1c017d18b3879835da0ef79dc4d3b708f2566762f1d5e |
| [libbluray-0.9.3.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.9.3.tar.bz2)   | 705 KB | a6366614ec45484b51fe94fcd1975b3b8716f90f038a33b24d59978de3863ce0 |
| [libdvdnav-5.0.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.1.tar.bz2)   | 346 KB | 72b1cb8266f163d4a1481b92c7b6c53e6dc9274d2a6befb08ffc351fe7a4a2a9 |
| [libdvdread-5.0.0-6-gcb1ae87.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.0-6-gcb1ae87.tar.gz)   | 121 KB | d2e4200c3c5d5f812892f9c14851c94e2f707d54e7328946c6397ac999f15f17 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.14.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.14.tar.gz)   | 4867 KB | 72b24ded17d687193c3366d0ebe7cde1e6b18f0df8c55438ac95be39e8a30613 |
| [mfx_dispatch-9f4a84d7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-9f4a84d7.tar.gz)   | 108 KB | e07d1024e86998ac3992620f5db0f999af51cc700f7de90da2ebbe1e8a3b6efe |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | a8de807631014615549d2356fd36641833b8288221cea214f8a72750efe93780 |
| [opus-1.1.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.1.3.tar.gz)   | 955 KB | 58b6fe802e7e30182e95d0cde890c0ace40b6f125cffc50635f0ad2eef69b633 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4b4af3ecaee05c8875a9b113c6a2f816f06f283fb882914e57b21c0b08b67b75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74be9fe9f85d18c45bdcbb018cebf12c74e2234aeecb4d4c4cb92d80bdd287e2 |
| [libtool-2.4.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.gz)   | 2570 KB | b38de44862a987293cd3d8dfae1c409d514b6c4e794ebc93648febf9afc38918 |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420f07e4b3abdf32bda9f5921e9ed3f1afdc3739098dc090150a42fd7fd |
| [libvpx-1.5.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.5.0.tar.bz2)   | 1861 KB | 306d67908625675f8e188d37a81fbfafdf5068b09d9aa52702b6fbe601c76797 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | af5b781418ba4fff556fa43c50086658ea8a2f31909c2b625c2ce913a1d9eb68 |
| [m4-1.4.17.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.17.tar.bz2)   | 1404 KB | 8e4e1f963932136ed45dcd5afb0c6e237e96a6fcdcd2a2fa6755040859500d70 |
| [pkg-config-0.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.gz)   | 1885 KB | 6b6eb31c6ec4421174578652c7e141fdaae2dabad1021f420d8713206ac1f845 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20160920-2245-stable.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20160920-2245-stable.tar.bz2)   | 713 KB | 6ba2d848eabbca0d9d2c2a12b263e02f856a81fce87fbc74df52a1097c88e39c |
| [x265_2.1-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.1-1.tar.gz)   | 1012 KB | 88fcb9af4ba52c0757ac9c0d8cd5ec79951a22905ae886897e06954353d6a643 |
| [yasm-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.3.0.tar.gz)   | 1457 KB | 3dce6601b495f5b3d45b59f7d2492a340ee7e84b5beca17e48f862502bd5603f |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18d648555e4fc6f64aad462e4ebb5a00a205617a2292c99a30fe157c1cec1e65 |

### Version: 1.0.3
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.gz)   | 1882 KB | 954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969 |
| [automake-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.15.tar.gz)   | 2191 KB | 7946e945a96e28152ba5a6beb0625ca715c6e32ac55f2e353ef54def0c8ed924 |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [cmake-3.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.3.2.tar.gz)   | 6424 KB | e75a178d6ebf182b048ebfe6e0657c49f0dc109779170bad7ffcb17463f2fc22 |
| [fdk-aac-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.4.tar.gz)   | 1939 KB | 5910fe788677ca13532e3f47b7afaa01d72334d46a2d5e1d1f080f1173ff15ab |
| [libav-12.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-12.tar.gz)   | 7401 KB | ca5cb22ba660f0bdc47817fdb9d99059a71f9eb0776c68cf8bef769a5ccc7534 |
| [fontconfig-2.12.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.12.1.tar.bz2)   | 1571 KB | b449a3e10c47e1d1c7a6ec6e2016cca73d3bd68fbbd4f0ae5cc6b573f7d6c7f3 |
| [freetype-2.6.5.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.6.5.tar.bz2)   | 1737 KB | e20a6e1400798fd5e3d831dd821b61c35b1f9a6465d6b18a53a9df4cf441acf0 |
| [fribidi-0.19.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.bz2)   | 633 KB | 08222a6212bbc2276a2d55c3bf370109ae4a35b689acbc66571ad2a670595a8e |
| [harfbuzz-1.3.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.3.0.tar.bz2)   | 1319 KB | b04be31633efee2cae1d62d46434587302554fa837224845a62565ec68a0334d |
| [jansson-2.6.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.6.tar.bz2)   | 311 KB | d2cc63ee7f6dcda6c9a8f0b558f94b8f25f048706b7cbd6a79d3e877b738cd4d |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235e84dfe4760ad3f352590a64b7bda1502a386c97d06229df356426e37686 |
| [libass-0.13.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.13.2.tar.gz)   | 474 KB | 8baccf663553b62977b1c017d18b3879835da0ef79dc4d3b708f2566762f1d5e |
| [libbluray-0.9.3.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.9.3.tar.bz2)   | 705 KB | a6366614ec45484b51fe94fcd1975b3b8716f90f038a33b24d59978de3863ce0 |
| [libdvdnav-5.0.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.1.tar.bz2)   | 346 KB | 72b1cb8266f163d4a1481b92c7b6c53e6dc9274d2a6befb08ffc351fe7a4a2a9 |
| [libdvdread-5.0.0-6-gcb1ae87.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.0-6-gcb1ae87.tar.gz)   | 121 KB | d2e4200c3c5d5f812892f9c14851c94e2f707d54e7328946c6397ac999f15f17 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.14.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.14.tar.gz)   | 4867 KB | 72b24ded17d687193c3366d0ebe7cde1e6b18f0df8c55438ac95be39e8a30613 |
| [mfx_dispatch-9f4a84d7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-9f4a84d7.tar.gz)   | 108 KB | e07d1024e86998ac3992620f5db0f999af51cc700f7de90da2ebbe1e8a3b6efe |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | a8de807631014615549d2356fd36641833b8288221cea214f8a72750efe93780 |
| [opus-1.1.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.1.3.tar.gz)   | 955 KB | 58b6fe802e7e30182e95d0cde890c0ace40b6f125cffc50635f0ad2eef69b633 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4b4af3ecaee05c8875a9b113c6a2f816f06f283fb882914e57b21c0b08b67b75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74be9fe9f85d18c45bdcbb018cebf12c74e2234aeecb4d4c4cb92d80bdd287e2 |
| [libtool-2.4.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.gz)   | 2570 KB | b38de44862a987293cd3d8dfae1c409d514b6c4e794ebc93648febf9afc38918 |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420f07e4b3abdf32bda9f5921e9ed3f1afdc3739098dc090150a42fd7fd |
| [libvpx-1.5.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.5.0.tar.bz2)   | 1861 KB | 306d67908625675f8e188d37a81fbfafdf5068b09d9aa52702b6fbe601c76797 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | af5b781418ba4fff556fa43c50086658ea8a2f31909c2b625c2ce913a1d9eb68 |
| [m4-1.4.17.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.17.tar.bz2)   | 1404 KB | 8e4e1f963932136ed45dcd5afb0c6e237e96a6fcdcd2a2fa6755040859500d70 |
| [pkg-config-0.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.gz)   | 1885 KB | 6b6eb31c6ec4421174578652c7e141fdaae2dabad1021f420d8713206ac1f845 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20160920-2245-stable.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20160920-2245-stable.tar.bz2)   | 713 KB | 6ba2d848eabbca0d9d2c2a12b263e02f856a81fce87fbc74df52a1097c88e39c |
| [x265_2.1-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.1-1.tar.gz)   | 1012 KB | 88fcb9af4ba52c0757ac9c0d8cd5ec79951a22905ae886897e06954353d6a643 |
| [yasm-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.3.0.tar.gz)   | 1457 KB | 3dce6601b495f5b3d45b59f7d2492a340ee7e84b5beca17e48f862502bd5603f |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18d648555e4fc6f64aad462e4ebb5a00a205617a2292c99a30fe157c1cec1e65 |

### Version: 1.0.2
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.gz)   | 1882 KB | 954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969 |
| [automake-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.15.tar.gz)   | 2191 KB | 7946e945a96e28152ba5a6beb0625ca715c6e32ac55f2e353ef54def0c8ed924 |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [cmake-3.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.3.2.tar.gz)   | 6424 KB | e75a178d6ebf182b048ebfe6e0657c49f0dc109779170bad7ffcb17463f2fc22 |
| [fdk-aac-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.4.tar.gz)   | 1939 KB | 5910fe788677ca13532e3f47b7afaa01d72334d46a2d5e1d1f080f1173ff15ab |
| [libav-12.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-12.tar.gz)   | 7401 KB | ca5cb22ba660f0bdc47817fdb9d99059a71f9eb0776c68cf8bef769a5ccc7534 |
| [fontconfig-2.12.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.12.1.tar.bz2)   | 1571 KB | b449a3e10c47e1d1c7a6ec6e2016cca73d3bd68fbbd4f0ae5cc6b573f7d6c7f3 |
| [freetype-2.6.5.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.6.5.tar.bz2)   | 1737 KB | e20a6e1400798fd5e3d831dd821b61c35b1f9a6465d6b18a53a9df4cf441acf0 |
| [fribidi-0.19.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.bz2)   | 633 KB | 08222a6212bbc2276a2d55c3bf370109ae4a35b689acbc66571ad2a670595a8e |
| [harfbuzz-1.3.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.3.0.tar.bz2)   | 1319 KB | b04be31633efee2cae1d62d46434587302554fa837224845a62565ec68a0334d |
| [jansson-2.6.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.6.tar.bz2)   | 311 KB | d2cc63ee7f6dcda6c9a8f0b558f94b8f25f048706b7cbd6a79d3e877b738cd4d |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235e84dfe4760ad3f352590a64b7bda1502a386c97d06229df356426e37686 |
| [libass-0.13.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.13.2.tar.gz)   | 474 KB | 8baccf663553b62977b1c017d18b3879835da0ef79dc4d3b708f2566762f1d5e |
| [libbluray-0.9.3.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.9.3.tar.bz2)   | 705 KB | a6366614ec45484b51fe94fcd1975b3b8716f90f038a33b24d59978de3863ce0 |
| [libdvdnav-5.0.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.1.tar.bz2)   | 346 KB | 72b1cb8266f163d4a1481b92c7b6c53e6dc9274d2a6befb08ffc351fe7a4a2a9 |
| [libdvdread-5.0.0-6-gcb1ae87.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.0-6-gcb1ae87.tar.gz)   | 121 KB | d2e4200c3c5d5f812892f9c14851c94e2f707d54e7328946c6397ac999f15f17 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.14.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.14.tar.gz)   | 4867 KB | 72b24ded17d687193c3366d0ebe7cde1e6b18f0df8c55438ac95be39e8a30613 |
| [mfx_dispatch-9f4a84d7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-9f4a84d7.tar.gz)   | 108 KB | e07d1024e86998ac3992620f5db0f999af51cc700f7de90da2ebbe1e8a3b6efe |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | a8de807631014615549d2356fd36641833b8288221cea214f8a72750efe93780 |
| [opus-1.1.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.1.3.tar.gz)   | 955 KB | 58b6fe802e7e30182e95d0cde890c0ace40b6f125cffc50635f0ad2eef69b633 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4b4af3ecaee05c8875a9b113c6a2f816f06f283fb882914e57b21c0b08b67b75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74be9fe9f85d18c45bdcbb018cebf12c74e2234aeecb4d4c4cb92d80bdd287e2 |
| [libtool-2.4.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.gz)   | 2570 KB | b38de44862a987293cd3d8dfae1c409d514b6c4e794ebc93648febf9afc38918 |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420f07e4b3abdf32bda9f5921e9ed3f1afdc3739098dc090150a42fd7fd |
| [libvpx-1.5.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.5.0.tar.bz2)   | 1861 KB | 306d67908625675f8e188d37a81fbfafdf5068b09d9aa52702b6fbe601c76797 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | af5b781418ba4fff556fa43c50086658ea8a2f31909c2b625c2ce913a1d9eb68 |
| [m4-1.4.17.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.17.tar.bz2)   | 1404 KB | 8e4e1f963932136ed45dcd5afb0c6e237e96a6fcdcd2a2fa6755040859500d70 |
| [pkg-config-0.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.gz)   | 1885 KB | 6b6eb31c6ec4421174578652c7e141fdaae2dabad1021f420d8713206ac1f845 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20160920-2245-stable.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20160920-2245-stable.tar.bz2)   | 713 KB | 6ba2d848eabbca0d9d2c2a12b263e02f856a81fce87fbc74df52a1097c88e39c |
| [x265_2.1-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.1-1.tar.gz)   | 1012 KB | 88fcb9af4ba52c0757ac9c0d8cd5ec79951a22905ae886897e06954353d6a643 |
| [yasm-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.3.0.tar.gz)   | 1457 KB | 3dce6601b495f5b3d45b59f7d2492a340ee7e84b5beca17e48f862502bd5603f |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18d648555e4fc6f64aad462e4ebb5a00a205617a2292c99a30fe157c1cec1e65 |

### Version: 1.0.1
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.gz)   | 1882 KB | 954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969 |
| [automake-1.15.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.15.tar.gz)   | 2191 KB | 7946e945a96e28152ba5a6beb0625ca715c6e32ac55f2e353ef54def0c8ed924 |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [cmake-3.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.3.2.tar.gz)   | 6424 KB | e75a178d6ebf182b048ebfe6e0657c49f0dc109779170bad7ffcb17463f2fc22 |
| [fdk-aac-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.4.tar.gz)   | 1939 KB | 5910fe788677ca13532e3f47b7afaa01d72334d46a2d5e1d1f080f1173ff15ab |
| [libav-12.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-12.tar.gz)   | 7401 KB | ca5cb22ba660f0bdc47817fdb9d99059a71f9eb0776c68cf8bef769a5ccc7534 |
| [fontconfig-2.12.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.12.1.tar.bz2)   | 1571 KB | b449a3e10c47e1d1c7a6ec6e2016cca73d3bd68fbbd4f0ae5cc6b573f7d6c7f3 |
| [freetype-2.6.5.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.6.5.tar.bz2)   | 1737 KB | e20a6e1400798fd5e3d831dd821b61c35b1f9a6465d6b18a53a9df4cf441acf0 |
| [fribidi-0.19.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.bz2)   | 633 KB | 08222a6212bbc2276a2d55c3bf370109ae4a35b689acbc66571ad2a670595a8e |
| [harfbuzz-1.3.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.3.0.tar.bz2)   | 1319 KB | b04be31633efee2cae1d62d46434587302554fa837224845a62565ec68a0334d |
| [jansson-2.6.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.6.tar.bz2)   | 311 KB | d2cc63ee7f6dcda6c9a8f0b558f94b8f25f048706b7cbd6a79d3e877b738cd4d |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235e84dfe4760ad3f352590a64b7bda1502a386c97d06229df356426e37686 |
| [libass-0.13.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.13.2.tar.gz)   | 474 KB | 8baccf663553b62977b1c017d18b3879835da0ef79dc4d3b708f2566762f1d5e |
| [libbluray-0.9.3.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.9.3.tar.bz2)   | 705 KB | a6366614ec45484b51fe94fcd1975b3b8716f90f038a33b24d59978de3863ce0 |
| [libdvdnav-5.0.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.1.tar.bz2)   | 346 KB | 72b1cb8266f163d4a1481b92c7b6c53e6dc9274d2a6befb08ffc351fe7a4a2a9 |
| [libdvdread-5.0.0-6-gcb1ae87.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.0-6-gcb1ae87.tar.gz)   | 121 KB | d2e4200c3c5d5f812892f9c14851c94e2f707d54e7328946c6397ac999f15f17 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.14.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.14.tar.gz)   | 4867 KB | 72b24ded17d687193c3366d0ebe7cde1e6b18f0df8c55438ac95be39e8a30613 |
| [mfx_dispatch-9f4a84d7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-9f4a84d7.tar.gz)   | 108 KB | e07d1024e86998ac3992620f5db0f999af51cc700f7de90da2ebbe1e8a3b6efe |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | a8de807631014615549d2356fd36641833b8288221cea214f8a72750efe93780 |
| [opus-1.1.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.1.3.tar.gz)   | 955 KB | 58b6fe802e7e30182e95d0cde890c0ace40b6f125cffc50635f0ad2eef69b633 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4b4af3ecaee05c8875a9b113c6a2f816f06f283fb882914e57b21c0b08b67b75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74be9fe9f85d18c45bdcbb018cebf12c74e2234aeecb4d4c4cb92d80bdd287e2 |
| [libtool-2.4.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.gz)   | 2570 KB | b38de44862a987293cd3d8dfae1c409d514b6c4e794ebc93648febf9afc38918 |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420f07e4b3abdf32bda9f5921e9ed3f1afdc3739098dc090150a42fd7fd |
| [libvpx-1.5.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.5.0.tar.bz2)   | 1861 KB | 306d67908625675f8e188d37a81fbfafdf5068b09d9aa52702b6fbe601c76797 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | af5b781418ba4fff556fa43c50086658ea8a2f31909c2b625c2ce913a1d9eb68 |
| [m4-1.4.17.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.17.tar.bz2)   | 1404 KB | 8e4e1f963932136ed45dcd5afb0c6e237e96a6fcdcd2a2fa6755040859500d70 |
| [pkg-config-0.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.gz)   | 1885 KB | 6b6eb31c6ec4421174578652c7e141fdaae2dabad1021f420d8713206ac1f845 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20160920-2245-stable.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20160920-2245-stable.tar.bz2)   | 713 KB | 6ba2d848eabbca0d9d2c2a12b263e02f856a81fce87fbc74df52a1097c88e39c |
| [x265_2.1-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.1-1.tar.gz)   | 1012 KB | 88fcb9af4ba52c0757ac9c0d8cd5ec79951a22905ae886897e06954353d6a643 |
| [yasm-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.3.0.tar.gz)   | 1457 KB | 3dce6601b495f5b3d45b59f7d2492a340ee7e84b5beca17e48f862502bd5603f |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18d648555e4fc6f64aad462e4ebb5a00a205617a2292c99a30fe157c1cec1e65 |

### Version: 1.0.0
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.gz)   | 1882 KB | 954bd69b391edc12d6a4a51a2dd1476543da5c6bbf05a95b59dc0dd6fd4c2969 |
| [automake-1.13.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.13.1.tar.gz)   | 2095 KB | 51bc10031847e9965c4f2c16a0a66552309ce28ea82b1afa8cef736643ebaa27 |
| [bzip2-1.0.6-official.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6-official.tar.gz)   | 763 KB | a2848f34fcd5d6cf47def00461fcb528a0484d8edef8208d6d2e2909dc61d9cd |
| [cmake-3.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.3.2.tar.gz)   | 6424 KB | e75a178d6ebf182b048ebfe6e0657c49f0dc109779170bad7ffcb17463f2fc22 |
| [fdk-aac-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-0.1.4.tar.gz)   | 1939 KB | 5910fe788677ca13532e3f47b7afaa01d72334d46a2d5e1d1f080f1173ff15ab |
| [libav-12.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-12.tar.gz)   | 7401 KB | ca5cb22ba660f0bdc47817fdb9d99059a71f9eb0776c68cf8bef769a5ccc7534 |
| [fontconfig-2.12.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.12.1.tar.bz2)   | 1571 KB | b449a3e10c47e1d1c7a6ec6e2016cca73d3bd68fbbd4f0ae5cc6b573f7d6c7f3 |
| [freetype-2.6.5.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.6.5.tar.bz2)   | 1737 KB | e20a6e1400798fd5e3d831dd821b61c35b1f9a6465d6b18a53a9df4cf441acf0 |
| [fribidi-0.19.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.7.tar.bz2)   | 633 KB | 08222a6212bbc2276a2d55c3bf370109ae4a35b689acbc66571ad2a670595a8e |
| [harfbuzz-1.3.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/harfbuzz-1.3.0.tar.bz2)   | 1319 KB | b04be31633efee2cae1d62d46434587302554fa837224845a62565ec68a0334d |
| [jansson-2.6.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/jansson-2.6.tar.bz2)   | 311 KB | d2cc63ee7f6dcda6c9a8f0b558f94b8f25f048706b7cbd6a79d3e877b738cd4d |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235e84dfe4760ad3f352590a64b7bda1502a386c97d06229df356426e37686 |
| [libass-0.13.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.13.2.tar.gz)   | 474 KB | 8baccf663553b62977b1c017d18b3879835da0ef79dc4d3b708f2566762f1d5e |
| [libbluray-0.9.3.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.9.3.tar.bz2)   | 705 KB | a6366614ec45484b51fe94fcd1975b3b8716f90f038a33b24d59978de3863ce0 |
| [libdvdnav-5.0.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.1.tar.bz2)   | 346 KB | 72b1cb8266f163d4a1481b92c7b6c53e6dc9274d2a6befb08ffc351fe7a4a2a9 |
| [libdvdread-5.0.0-6-gcb1ae87.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.0-6-gcb1ae87.tar.gz)   | 121 KB | d2e4200c3c5d5f812892f9c14851c94e2f707d54e7328946c6397ac999f15f17 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147b7f806ec3d007843b38e19f42a5b7c65894a57ffc297a76b0dcd5f675d76 |
| [libiconv-1.14.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.14.tar.gz)   | 4867 KB | 72b24ded17d687193c3366d0ebe7cde1e6b18f0df8c55438ac95be39e8a30613 |
| [mfx_dispatch-9f4a84d7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mfx_dispatch-9f4a84d7.tar.gz)   | 108 KB | e07d1024e86998ac3992620f5db0f999af51cc700f7de90da2ebbe1e8a3b6efe |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | a8de807631014615549d2356fd36641833b8288221cea214f8a72750efe93780 |
| [opus-1.1.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/opus-1.1.3.tar.gz)   | 955 KB | 58b6fe802e7e30182e95d0cde890c0ace40b6f125cffc50635f0ad2eef69b633 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4b4af3ecaee05c8875a9b113c6a2f816f06f283fb882914e57b21c0b08b67b75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74be9fe9f85d18c45bdcbb018cebf12c74e2234aeecb4d4c4cb92d80bdd287e2 |
| [libtool-2.4.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.gz)   | 2570 KB | b38de44862a987293cd3d8dfae1c409d514b6c4e794ebc93648febf9afc38918 |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420f07e4b3abdf32bda9f5921e9ed3f1afdc3739098dc090150a42fd7fd |
| [libvpx-1.5.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-1.5.0.tar.bz2)   | 1861 KB | 306d67908625675f8e188d37a81fbfafdf5068b09d9aa52702b6fbe601c76797 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | af5b781418ba4fff556fa43c50086658ea8a2f31909c2b625c2ce913a1d9eb68 |
| [m4-1.4.17.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.17.tar.bz2)   | 1404 KB | 8e4e1f963932136ed45dcd5afb0c6e237e96a6fcdcd2a2fa6755040859500d70 |
| [pkg-config-0.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.gz)   | 1885 KB | 6b6eb31c6ec4421174578652c7e141fdaae2dabad1021f420d8713206ac1f845 |
| [pthreads-w32-2-9-1-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-9-1-release.tar.gz)   | 360 KB | e6aca7aea8de33d9c8580bcb3a0ea3ec0a7ace4ba3f4e263ac7c7b66bc95fb4d |
| [x264-snapshot-20160920-2245-stable.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-snapshot-20160920-2245-stable.tar.bz2)   | 713 KB | 6ba2d848eabbca0d9d2c2a12b263e02f856a81fce87fbc74df52a1097c88e39c |
| [x265_2.1-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_2.1-1.tar.gz)   | 1012 KB | 88fcb9af4ba52c0757ac9c0d8cd5ec79951a22905ae886897e06954353d6a643 |
| [yasm-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.3.0.tar.gz)   | 1457 KB | 3dce6601b495f5b3d45b59f7d2492a340ee7e84b5beca17e48f862502bd5603f |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18d648555e4fc6f64aad462e4ebb5a00a205617a2292c99a30fe157c1cec1e65 |

### Version: 0.9.9
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [a52dec-0.7.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/a52dec-0.7.4.tar.gz)   | 237 KB | 54981AB08FC09A675B9924372CF0CCA5AA5363B918C4C19065C2D40E2858BE47 |
| [autoconf-2.69.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.bz2)   | 1405 KB | 0A5AAD0E5984B954C2D211280FEC673FF61E387BD08E3F6D074C6026E4CB0AE1 |
| [automake-1.13.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.13.1.tar.bz2)   | 1578 KB | AF90A75075EA740B0A36E7B5CC73A1EBE7C5ED1DD4D0E7CD22E9033716F19C5F |
| [bzip2-1.0.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6.tar.gz)   | 776 KB | DF4E9F2299999BFB6B9EA01C2A2ED0D2B012F551253D588F014E653941602907 |
| [faac-1.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/faac-1.28.tar.gz)   | 662 KB | C5141199F4CFB17D749C36BA8CFE4B25F838DA67C22F0FEC40228B6B9C3D19DF |
| [faad2-2.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/faad2-2.7.tar.gz)   | 1110 KB | EE26ED1E177C0CD8FA8458A481B14A0B24CA0B51468C8B4C8B676FD3CECCD330 |
| [fdk-aac-v0.1.1-6-gbae4553.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-v0.1.1-6-gbae4553.tar.bz2)   | 1800 KB | F08584D59A02DB5FACF548AE860C64D2870DB63477F605AF763C161A1508DCBC |
| [libav-v9.6.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-v9.6.tar.bz2)   | 4563 KB | EA41941866FB64D7E363684A4705574F65786BD9EB0FE1F796DEE4C0D459AA52 |
| [fontconfig-2.8.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.8.0.tar.gz)   | 1512 KB | FA2A1C6EEA654D9FCE7A4B1220F10C99CDEC848DCCAF1625C01F076B31382335 |
| [freetype-2.4.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.4.7.tar.bz2)   | 1455 KB | BA22620479954582371286268EF75E6E932C0270EE67D6797BBF3ED9D31A5D77 |
| [fribidi-0.19.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.2.tar.gz)   | 653 KB | 49CF91586E48B52FE25872FF66C1DA0DFF0DAAC2593F9F300E2AF12F44F64177 |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235E84DFE4760AD3F352590A64B7BDA1502A386C97D06229DF356426E37686 |
| [libass-0.10.0-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.10.0-1.tar.gz)   | 727 KB | A0C652F4A5C1BFD58CD47FF627FFF2DFBD471B40F765AA96FD1B251C0058B867 |
| [libbluray-0.2.3.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.2.3.tar.bz2)   | 454 KB | 2C65CFB02AEEC31721F9EA65EE2C085A9BFE163E99DD01B52CCB3F53BA205EEA |
| [libdvdnav-svn1168.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-svn1168.tar.gz)   | 1801 KB | 7CF4FF6AB0B5D3DB3C300FC3CDB24E1AD59F22DD90352DF075A604BC698D01C7 |
| [libdvdread-svn1168.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-svn1168.tar.gz)   | 923 KB | A489B618962E31A2B151B2E6D7B0C3FCB42CCCC196EC7CB352C559898C3F1F1E |
| [libiconv-1.13.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.13.tar.bz2)   | 3859 KB | F29298BF34AEF55E20F79C5D658E8E5D41FE98CCB497308F75A34B927F81C82E |
| [libmkv-0.6.5-0-g82075ae.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libmkv-0.6.5-0-g82075ae.tar.gz)   | 31 KB | 7314A296C68F42B826164074A96E247E52D8EF9287C21EBC5FE1BF9E73643E97 |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | A8DE807631014615549D2356FD36641833B8288221CEA214F8A72750EFE93780 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4B4AF3ECAEE05C8875A9B113C6A2F816F06F283FB882914E57B21C0B08B67B75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74BE9FE9F85D18C45BDCBB018CEBF12C74E2234AEECB4D4C4CB92D80BDD287E2 |
| [libtool-2.4.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.bz2)   | 1665 KB | 7C2441C5B017311D51681345DC159A47654E065109E52ABA5788BE33463458BF |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420F07E4B3ABDF32BDA9F5921E9ED3F1AFDC3739098DC090150A42FD7FD |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | AF5B781418BA4FFF556FA43C50086658EA8A2F31909C2B625C2CE913A1D9EB68 |
| [m4-1.4.16.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.16.tar.bz2)   | 1228 KB | 42500C1FDDD90BCB161E6B58DE931D769929C495C124112D67428A23543DB90C |
| [mp4v2-trunk-r355.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mp4v2-trunk-r355.tar.bz2)   | 464 KB | 5B7D4E62DF506B1246463DA82CC2F02415EB462E6CCD5848F98F5CDCFC1F3D4F |
| [mpeg2dec-0.5.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mpeg2dec-0.5.1.tar.gz)   | 510 KB | 161539061AA89864968A5150ED6C6A028A830C4868F7DD7C500732BAEF47FB71 |
| [pthreads-w32-cvs20100909.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-cvs20100909.tar.bz2)   | 259 KB | FC1AF04379AC8E307C3C3F8FB7FE3594B5D724F2DF0C59FFF1FE31479C6D50F9 |
| [x264-r2273-b3065e6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-r2273-b3065e6.tar.gz)   | 665 KB | 956C82C9318740EF3744CF6E752FB6181BE0716273E2E8976306624F0864A815 |
| [yasm-1.2.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.2.0.tar.gz)   | 1402 KB | 768FFAB457B90A20A6D895C39749ADB547C1B7CB5C108E84B151A838A23CCF31 |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18D648555E4FC6F64AAD462E4EBB5A00A205617A2292C99A30FE157C1CEC1E65 |

### Version: 0.9.8
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [a52dec-0.7.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/a52dec-0.7.4.tar.gz)   | 237 KB | 54981AB08FC09A675B9924372CF0CCA5AA5363B918C4C19065C2D40E2858BE47 |
| [bzip2-1.0.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6.tar.gz)   | 776 KB | DF4E9F2299999BFB6B9EA01C2A2ED0D2B012F551253D588F014E653941602907 |
| [faac-1.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/faac-1.28.tar.gz)   | 662 KB | C5141199F4CFB17D749C36BA8CFE4B25F838DA67C22F0FEC40228B6B9C3D19DF |
| [faad2-2.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/faad2-2.7.tar.gz)   | 1110 KB | EE26ED1E177C0CD8FA8458A481B14A0B24CA0B51468C8B4C8B676FD3CECCD330 |
| [ffmpeg-v0.7-1696-gcae4f4b.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/ffmpeg-v0.7-1696-gcae4f4b.tar.bz2)   | 4143 KB | F39B2EA8F47DB9C84C9BB091707312CD19B927D8F4A957C20222ADD1A5DD2497 |
| [fontconfig-2.8.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.8.0.tar.gz)   | 1512 KB | FA2A1C6EEA654D9FCE7A4B1220F10C99CDEC848DCCAF1625C01F076B31382335 |
| [freetype-2.4.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.4.7.tar.bz2)   | 1455 KB | BA22620479954582371286268EF75E6E932C0270EE67D6797BBF3ED9D31A5D77 |
| [fribidi-0.19.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.2.tar.gz)   | 653 KB | 49CF91586E48B52FE25872FF66C1DA0DFF0DAAC2593F9F300E2AF12F44F64177 |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235E84DFE4760AD3F352590A64B7BDA1502A386C97D06229DF356426E37686 |
| [libass-0.10.0-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.10.0-1.tar.gz)   | 727 KB | A0C652F4A5C1BFD58CD47FF627FFF2DFBD471B40F765AA96FD1B251C0058B867 |
| [libbluray-0.0.1-pre-213-ga869da8.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.0.1-pre-213-ga869da8.tar.gz)   | 236 KB | 4AA7127201A5D3D4148D99C37C7701EDE6E0707456DACC8A59464DC68E231B76 |
| [libdca-r81-strapped.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdca-r81-strapped.tar.gz)   | 511 KB | AB2519AF6C2F12411A2BD674B83615AF9B0D5FB09F28AD5DAB714EA1BFAB9DF1 |
| [libdvdnav-svn1168.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-svn1168.tar.gz)   | 1801 KB | 7CF4FF6AB0B5D3DB3C300FC3CDB24E1AD59F22DD90352DF075A604BC698D01C7 |
| [libdvdread-svn1168.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-svn1168.tar.gz)   | 923 KB | A489B618962E31A2B151B2E6D7B0C3FCB42CCCC196EC7CB352C559898C3F1F1E |
| [libiconv-1.13.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.13.tar.bz2)   | 3859 KB | F29298BF34AEF55E20F79C5D658E8E5D41FE98CCB497308F75A34B927F81C82E |
| [libmkv-0.6.5-0-g82075ae.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libmkv-0.6.5-0-g82075ae.tar.gz)   | 31 KB | 7314A296C68F42B826164074A96E247E52D8EF9287C21EBC5FE1BF9E73643E97 |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | A8DE807631014615549D2356FD36641833B8288221CEA214F8A72750EFE93780 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4B4AF3ECAEE05C8875A9B113C6A2F816F06F283FB882914E57B21C0B08B67B75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74BE9FE9F85D18C45BDCBB018CEBF12C74E2234AEECB4D4C4CB92D80BDD287E2 |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420F07E4B3ABDF32BDA9F5921E9ED3F1AFDC3739098DC090150A42FD7FD |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | AF5B781418BA4FFF556FA43C50086658EA8A2F31909C2B625C2CE913A1D9EB68 |
| [mp4v2-trunk-r355.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mp4v2-trunk-r355.tar.bz2)   | 464 KB | 5B7D4E62DF506B1246463DA82CC2F02415EB462E6CCD5848F98F5CDCFC1F3D4F |
| [mpeg2dec-0.5.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mpeg2dec-0.5.1.tar.gz)   | 510 KB | 161539061AA89864968A5150ED6C6A028A830C4868F7DD7C500732BAEF47FB71 |
| [pthreads-w32-cvs20100909.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-cvs20100909.tar.bz2)   | 259 KB | FC1AF04379AC8E307C3C3F8FB7FE3594B5D724F2DF0C59FFF1FE31479C6D50F9 |
| [x264-r2146-bcd41db.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-r2146-bcd41db.tar.gz)   | 640 KB | 7B3D0AD309426AD49FF21DF4D2EE5553B5769BC2BF2B7AE50F37F5FC72D190B1 |
| [yasm-1.1.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.1.0.tar.gz)   | 1376 KB | E5D56B582F3D0C30ED5C4FC221063E4175602307EA645520889458133671C232 |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18D648555E4FC6F64AAD462E4EBB5A00A205617A2292C99A30FE157C1CEC1E65 |

### Version: 0.9.6
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [a52dec-0.7.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/a52dec-0.7.4.tar.gz)   | 237 KB | 54981AB08FC09A675B9924372CF0CCA5AA5363B918C4C19065C2D40E2858BE47 |
| [bzip2-1.0.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6.tar.gz)   | 776 KB | DF4E9F2299999BFB6B9EA01C2A2ED0D2B012F551253D588F014E653941602907 |
| [faac-1.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/faac-1.28.tar.gz)   | 662 KB | C5141199F4CFB17D749C36BA8CFE4B25F838DA67C22F0FEC40228B6B9C3D19DF |
| [faad2-2.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/faad2-2.7.tar.gz)   | 1110 KB | EE26ED1E177C0CD8FA8458A481B14A0B24CA0B51468C8B4C8B676FD3CECCD330 |
| [ffmpeg-v0.7-1696-gcae4f4b.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/ffmpeg-v0.7-1696-gcae4f4b.tar.bz2)   | 4143 KB | F39B2EA8F47DB9C84C9BB091707312CD19B927D8F4A957C20222ADD1A5DD2497 |
| [fontconfig-2.8.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.8.0.tar.gz)   | 1512 KB | FA2A1C6EEA654D9FCE7A4B1220F10C99CDEC848DCCAF1625C01F076B31382335 |
| [freetype-2.4.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.4.7.tar.bz2)   | 1455 KB | BA22620479954582371286268EF75E6E932C0270EE67D6797BBF3ED9D31A5D77 |
| [fribidi-0.19.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.2.tar.gz)   | 653 KB | 49CF91586E48B52FE25872FF66C1DA0DFF0DAAC2593F9F300E2AF12F44F64177 |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235E84DFE4760AD3F352590A64B7BDA1502A386C97D06229DF356426E37686 |
| [libass-0.10.0-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.10.0-1.tar.gz)   | 727 KB | A0C652F4A5C1BFD58CD47FF627FFF2DFBD471B40F765AA96FD1B251C0058B867 |
| [libbluray-0.0.1-pre-213-ga869da8.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.0.1-pre-213-ga869da8.tar.gz)   | 236 KB | 4AA7127201A5D3D4148D99C37C7701EDE6E0707456DACC8A59464DC68E231B76 |
| [libdca-r81-strapped.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdca-r81-strapped.tar.gz)   | 511 KB | AB2519AF6C2F12411A2BD674B83615AF9B0D5FB09F28AD5DAB714EA1BFAB9DF1 |
| [libdvdnav-svn1168.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-svn1168.tar.gz)   | 1801 KB | 7CF4FF6AB0B5D3DB3C300FC3CDB24E1AD59F22DD90352DF075A604BC698D01C7 |
| [libdvdread-svn1168.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-svn1168.tar.gz)   | 923 KB | A489B618962E31A2B151B2E6D7B0C3FCB42CCCC196EC7CB352C559898C3F1F1E |
| [libiconv-1.13.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.13.tar.bz2)   | 3859 KB | F29298BF34AEF55E20F79C5D658E8E5D41FE98CCB497308F75A34B927F81C82E |
| [libmkv-0.6.5-0-g82075ae.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libmkv-0.6.5-0-g82075ae.tar.gz)   | 31 KB | 7314A296C68F42B826164074A96E247E52D8EF9287C21EBC5FE1BF9E73643E97 |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | A8DE807631014615549D2356FD36641833B8288221CEA214F8A72750EFE93780 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4B4AF3ECAEE05C8875A9B113C6A2F816F06F283FB882914E57B21C0B08B67B75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74BE9FE9F85D18C45BDCBB018CEBF12C74E2234AEECB4D4C4CB92D80BDD287E2 |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420F07E4B3ABDF32BDA9F5921E9ED3F1AFDC3739098DC090150A42FD7FD |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | AF5B781418BA4FFF556FA43C50086658EA8A2F31909C2B625C2CE913A1D9EB68 |
| [mp4v2-trunk-r355.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mp4v2-trunk-r355.tar.bz2)   | 464 KB | 5B7D4E62DF506B1246463DA82CC2F02415EB462E6CCD5848F98F5CDCFC1F3D4F |
| [mpeg2dec-0.5.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mpeg2dec-0.5.1.tar.gz)   | 510 KB | 161539061AA89864968A5150ED6C6A028A830C4868F7DD7C500732BAEF47FB71 |
| [pthreads-w32-cvs20100909.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-cvs20100909.tar.bz2)   | 259 KB | FC1AF04379AC8E307C3C3F8FB7FE3594B5D724F2DF0C59FFF1FE31479C6D50F9 |
| [x264-r2146-bcd41db.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-r2146-bcd41db.tar.gz)   | 640 KB | 7B3D0AD309426AD49FF21DF4D2EE5553B5769BC2BF2B7AE50F37F5FC72D190B1 |
| [yasm-1.1.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.1.0.tar.gz)   | 1376 KB | E5D56B582F3D0C30ED5C4FC221063E4175602307EA645520889458133671C232 |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18D648555E4FC6F64AAD462E4EBB5A00A205617A2292C99A30FE157C1CEC1E65 |

### Version: 0.9.5
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [a52dec-0.7.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/a52dec-0.7.4.tar.gz)   | 237 KB | 54981AB08FC09A675B9924372CF0CCA5AA5363B918C4C19065C2D40E2858BE47 |
| [bzip2-1.0.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6.tar.gz)   | 776 KB | DF4E9F2299999BFB6B9EA01C2A2ED0D2B012F551253D588F014E653941602907 |
| [faac-1.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/faac-1.28.tar.gz)   | 662 KB | C5141199F4CFB17D749C36BA8CFE4B25F838DA67C22F0FEC40228B6B9C3D19DF |
| [faad2-2.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/faad2-2.7.tar.gz)   | 1110 KB | EE26ED1E177C0CD8FA8458A481B14A0B24CA0B51468C8B4C8B676FD3CECCD330 |
| [ffmpeg-r25689.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/ffmpeg-r25689.tar.bz2)   | 3888 KB | 0E57E4153082C7269B63400097272A403612D44ABBE3BD692C291B29AA0457C9 |
| [fontconfig-2.8.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.8.0.tar.gz)   | 1512 KB | FA2A1C6EEA654D9FCE7A4B1220F10C99CDEC848DCCAF1625C01F076B31382335 |
| [freetype-2.3.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.3.9.tar.gz)   | 1767 KB | 3C3FC489C75AF93E9F4367951114B0274BDDEF60D70FFE419B7E22CDA210B9C0 |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235E84DFE4760AD3F352590A64B7BDA1502A386C97D06229DF356426E37686 |
| [libass-0.9.9.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.9.9.tar.bz2)   | 274 KB | AA2DF48567EC60FF05456419C723BCF5F5686FA54282CD20A2FFC26C9831858B |
| [libbluray-0.0.1-pre-16-g1aab213.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.0.1-pre-16-g1aab213.tar.gz)   | 213 KB | 33B1393E093AA3A1EB3235F494E505F01D17AB923A4E6262B96059DEC9439627 |
| [libdca-r81-strapped.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdca-r81-strapped.tar.gz)   | 511 KB | AB2519AF6C2F12411A2BD674B83615AF9B0D5FB09F28AD5DAB714EA1BFAB9DF1 |
| [libdvdnav-svn1168.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-svn1168.tar.gz)   | 1801 KB | 7CF4FF6AB0B5D3DB3C300FC3CDB24E1AD59F22DD90352DF075A604BC698D01C7 |
| [libdvdread-svn1168.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-svn1168.tar.gz)   | 923 KB | A489B618962E31A2B151B2E6D7B0C3FCB42CCCC196EC7CB352C559898C3F1F1E |
| [libiconv-1.13.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.13.tar.bz2)   | 3859 KB | F29298BF34AEF55E20F79C5D658E8E5D41FE98CCB497308F75A34B927F81C82E |
| [libmkv-0.6.4.1-0-ga80e593.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libmkv-0.6.4.1-0-ga80e593.tar.bz2)   | 27 KB | D1EEB2B4E5F10825F43B63679C45F224576C3D492D53DAC55CD41E872513580A |
| [libogg-1.1.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.1.3.tar.gz)   | 391 KB | 645676DD006C8424FDE52DF2EDD0F52D6402B12C563B50C46E9540083241D50C |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4B4AF3ECAEE05C8875A9B113C6A2F816F06F283FB882914E57B21C0B08B67B75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74BE9FE9F85D18C45BDCBB018CEBF12C74E2234AEECB4D4C4CB92D80BDD287E2 |
| [libvorbis-aotuv_b5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b5.tar.gz)   | 1314 KB | 1E3C5B974E3D16A924EB0AF12516A2B0B14AAE24D46D32395CD997D833E84509 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | AF5B781418BA4FFF556FA43C50086658EA8A2F31909C2B625C2CE913A1D9EB68 |
| [mp4v2-trunk-r355.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mp4v2-trunk-r355.tar.bz2)   | 464 KB | 5B7D4E62DF506B1246463DA82CC2F02415EB462E6CCD5848F98F5CDCFC1F3D4F |
| [mpeg2dec-0.5.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mpeg2dec-0.5.1.tar.gz)   | 510 KB | 161539061AA89864968A5150ED6C6A028A830C4868F7DD7C500732BAEF47FB71 |
| [pthreads-w32-cvs20100909.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-cvs20100909.tar.bz2)   | 259 KB | FC1AF04379AC8E307C3C3F8FB7FE3594B5D724F2DF0C59FFF1FE31479C6D50F9 |
| [x264-r1834-a51816a.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-r1834-a51816a.tar.gz)   | 564 KB | 48C789D1D1874D02CC6EB3DCE47B4C9BEB9DEE97BD33A03F89F22FC1DDAE83D3 |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18D648555E4FC6F64AAD462E4EBB5A00A205617A2292C99A30FE157C1CEC1E65 |

### Version: 0.9.4
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [a52dec-0.7.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/a52dec-0.7.4.tar.gz)   | 237 KB | 54981AB08FC09A675B9924372CF0CCA5AA5363B918C4C19065C2D40E2858BE47 |
| [bzip2-1.0.5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.5.tar.gz)   | 828 KB | E9DA16BED2D83A542C2B6F8B1F53A26AC602C10FAB002D0E8D58868C68ADA250 |
| [faac-1.28.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/faac-1.28.tar.gz)   | 662 KB | C5141199F4CFB17D749C36BA8CFE4B25F838DA67C22F0FEC40228B6B9C3D19DF |
| [faad2-2.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/faad2-2.7.tar.gz)   | 1110 KB | EE26ED1E177C0CD8FA8458A481B14A0B24CA0B51468C8B4C8B676FD3CECCD330 |
| [ffmpeg-r19067.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/ffmpeg-r19067.tar.bz2)   | 2734 KB | 9F316DF8BBEDA39711854841E4AC7A3C55864D4DBD3E3AA3F995942E71D358F8 |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235E84DFE4760AD3F352590A64B7BDA1502A386C97D06229DF356426E37686 |
| [libdca-r81-strapped.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdca-r81-strapped.tar.gz)   | 511 KB | AB2519AF6C2F12411A2BD674B83615AF9B0D5FB09F28AD5DAB714EA1BFAB9DF1 |
| [libdvdnav-svn1168.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-svn1168.tar.gz)   | 1801 KB | 7CF4FF6AB0B5D3DB3C300FC3CDB24E1AD59F22DD90352DF075A604BC698D01C7 |
| [libdvdread-svn1168.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-svn1168.tar.gz)   | 923 KB | A489B618962E31A2B151B2E6D7B0C3FCB42CCCC196EC7CB352C559898C3F1F1E |
| [libiconv-1.13.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.13.tar.bz2)   | 3859 KB | F29298BF34AEF55E20F79C5D658E8E5D41FE98CCB497308F75A34B927F81C82E |
| [libmkv-0.6.4.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libmkv-0.6.4.tar.bz2)   | 246 KB | 525B6E3982A04CE57850DF5AEF5E08653EB35C0581E586660966BA4DC7D41C26 |
| [libogg-1.1.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.1.3.tar.gz)   | 391 KB | 645676DD006C8424FDE52DF2EDD0F52D6402B12C563B50C46E9540083241D50C |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4B4AF3ECAEE05C8875A9B113C6A2F816F06F283FB882914E57B21C0B08B67B75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74BE9FE9F85D18C45BDCBB018CEBF12C74E2234AEECB4D4C4CB92D80BDD287E2 |
| [libvorbis-aotuv_b5.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b5.tar.gz)   | 1314 KB | 1E3C5B974E3D16A924EB0AF12516A2B0B14AAE24D46D32395CD997D833E84509 |
| [mp4v2-trunk-r355.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mp4v2-trunk-r355.tar.bz2)   | 464 KB | 5B7D4E62DF506B1246463DA82CC2F02415EB462E6CCD5848F98F5CDCFC1F3D4F |
| [mpeg2dec-0.5.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mpeg2dec-0.5.1.tar.gz)   | 510 KB | 161539061AA89864968A5150ED6C6A028A830C4868F7DD7C500732BAEF47FB71 |
| [pthreads-w32-2-8-0-release.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-2-8-0-release.tar.gz)   | 323 KB | FF7A2874B04581ED344F7D3BB0548D7798891216EEBCEE830887B37C85AB48FD |
| [x264-r1347-5ddd61b.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-r1347-5ddd61b.tar.gz)   | 2923 KB | D3C931331E883CD3674A2DCCB44E29B1C5283CE2E0CC4E50E7428608F8F08342 |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18D648555E4FC6F64AAD462E4EBB5A00A205617A2292C99A30FE157C1CEC1E65 |

### Version: 0.10.5
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.bz2)   | 1405 KB | 0A5AAD0E5984B954C2D211280FEC673FF61E387BD08E3F6D074C6026E4CB0AE1 |
| [automake-1.13.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.13.1.tar.bz2)   | 1578 KB | AF90A75075EA740B0A36E7B5CC73A1EBE7C5ED1DD4D0E7CD22E9033716F19C5F |
| [bzip2-1.0.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6.tar.gz)   | 776 KB | DF4E9F2299999BFB6B9EA01C2A2ED0D2B012F551253D588F014E653941602907 |
| [cmake-3.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.3.2.tar.gz)   | 6424 KB | E75A178D6EBF182B048EBFE6E0657C49F0DC109779170BAD7FFCB17463F2FC22 |
| [fdk-aac-v0.1.1-6-gbae4553.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-v0.1.1-6-gbae4553.tar.bz2)   | 1800 KB | F08584D59A02DB5FACF548AE860C64D2870DB63477F605AF763C161A1508DCBC |
| [libav-v10.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-v10.1.tar.bz2)   | 5201 KB | BC3807426D4E73FE8C245730B0DF4BA95766CF7E17E47C738EE302F73D066AC9 |
| [fontconfig-2.8.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.8.0.tar.gz)   | 1512 KB | FA2A1C6EEA654D9FCE7A4B1220F10C99CDEC848DCCAF1625C01F076B31382335 |
| [freetype-2.4.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.4.7.tar.bz2)   | 1455 KB | BA22620479954582371286268EF75E6E932C0270EE67D6797BBF3ED9D31A5D77 |
| [fribidi-0.19.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.2.tar.gz)   | 653 KB | 49CF91586E48B52FE25872FF66C1DA0DFF0DAAC2593F9F300E2AF12F44F64177 |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235E84DFE4760AD3F352590A64B7BDA1502A386C97D06229DF356426E37686 |
| [libass-0.10.0-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.10.0-1.tar.gz)   | 727 KB | A0C652F4A5C1BFD58CD47FF627FFF2DFBD471B40F765AA96FD1B251C0058B867 |
| [libbluray-0.5.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.5.0.tar.bz2)   | 542 KB | D414B548FF97C081E1A2F337C0904F44E65D91A00D2EFA4A46A1ECD3DE285B4D |
| [libdvdnav-5.0.1-0-gaa3659d.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.1-0-gaa3659d.tar.gz)   | 124 KB | 574B7AF7FF52E21048AB62C0B14271E651FAAFB5D46F8EFC64DBD82FF34E162B |
| [libdvdread-5.0.0-6-gcb1ae87.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.0-6-gcb1ae87.tar.gz)   | 121 KB | D2E4200C3C5D5F812892F9C14851C94E2F707D54E7328946C6397AC999F15F17 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147B7F806EC3D007843B38E19F42A5B7C65894A57FFC297A76B0DCD5F675D76 |
| [libiconv-1.13.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.13.tar.bz2)   | 3859 KB | F29298BF34AEF55E20F79C5D658E8E5D41FE98CCB497308F75A34B927F81C82E |
| [libmfx-v2014.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libmfx-v2014.tar.bz2)   | 181 KB | DF1F19EED25BDF017EDA576F50C04E9557569EB67D91BAE19F7B197E87268508 |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | A8DE807631014615549D2356FD36641833B8288221CEA214F8A72750EFE93780 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4B4AF3ECAEE05C8875A9B113C6A2F816F06F283FB882914E57B21C0B08B67B75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74BE9FE9F85D18C45BDCBB018CEBF12C74E2234AEECB4D4C4CB92D80BDD287E2 |
| [libtool-2.4.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.bz2)   | 1665 KB | 7C2441C5B017311D51681345DC159A47654E065109E52ABA5788BE33463458BF |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420F07E4B3ABDF32BDA9F5921E9ED3F1AFDC3739098DC090150A42FD7FD |
| [libvpx-v1.3.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-v1.3.0.tar.bz2)   | 2035 KB | D3DCC8D84AF51C6C382B214397C62402E37A799E8EBCDA6F4217AEF0010451A9 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | AF5B781418BA4FFF556FA43C50086658EA8A2F31909C2B625C2CE913A1D9EB68 |
| [m4-1.4.16.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.16.tar.bz2)   | 1228 KB | 42500C1FDDD90BCB161E6B58DE931D769929C495C124112D67428A23543DB90C |
| [pkg-config-0.28.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.bz2)   | 1530 KB | DF11472DA5745FABB015B2928836FF4232C005F1551FD79C7893017239CEC977 |
| [pthreads-w32-cvs20100909.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-cvs20100909.tar.bz2)   | 259 KB | FC1AF04379AC8E307C3C3F8FB7FE3594B5D724F2DF0C59FFF1FE31479C6D50F9 |
| [x264-r2479-dd79a61.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-r2479-dd79a61.tar.gz)   | 767 KB | 7307A83085F4110F8AE690748F00B5ACB4882EC34B83EF260FEC264C018C49E9 |
| [x265_1.9.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_1.9.tar.gz)   | 933 KB | 3E4654133ED957A98708FDB4CB9A154D9E80922B84E26E43FC462A101C5B15C8 |
| [yasm-1.2.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.2.0.tar.gz)   | 1402 KB | 768FFAB457B90A20A6D895C39749ADB547C1B7CB5C108E84B151A838A23CCF31 |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18D648555E4FC6F64AAD462E4EBB5A00A205617A2292C99A30FE157C1CEC1E65 |

### Version: 0.10.3
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.bz2)   | 1405 KB | 0A5AAD0E5984B954C2D211280FEC673FF61E387BD08E3F6D074C6026E4CB0AE1 |
| [automake-1.13.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.13.1.tar.bz2)   | 1578 KB | AF90A75075EA740B0A36E7B5CC73A1EBE7C5ED1DD4D0E7CD22E9033716F19C5F |
| [bzip2-1.0.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6.tar.gz)   | 776 KB | DF4E9F2299999BFB6B9EA01C2A2ED0D2B012F551253D588F014E653941602907 |
| [cmake-3.3.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.3.2.tar.gz)   | 6424 KB | E75A178D6EBF182B048EBFE6E0657C49F0DC109779170BAD7FFCB17463F2FC22 |
| [fdk-aac-v0.1.1-6-gbae4553.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-v0.1.1-6-gbae4553.tar.bz2)   | 1800 KB | F08584D59A02DB5FACF548AE860C64D2870DB63477F605AF763C161A1508DCBC |
| [libav-v10.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-v10.1.tar.bz2)   | 5201 KB | BC3807426D4E73FE8C245730B0DF4BA95766CF7E17E47C738EE302F73D066AC9 |
| [fontconfig-2.8.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.8.0.tar.gz)   | 1512 KB | FA2A1C6EEA654D9FCE7A4B1220F10C99CDEC848DCCAF1625C01F076B31382335 |
| [freetype-2.4.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.4.7.tar.bz2)   | 1455 KB | BA22620479954582371286268EF75E6E932C0270EE67D6797BBF3ED9D31A5D77 |
| [fribidi-0.19.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.2.tar.gz)   | 653 KB | 49CF91586E48B52FE25872FF66C1DA0DFF0DAAC2593F9F300E2AF12F44F64177 |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235E84DFE4760AD3F352590A64B7BDA1502A386C97D06229DF356426E37686 |
| [libass-0.10.0-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.10.0-1.tar.gz)   | 727 KB | A0C652F4A5C1BFD58CD47FF627FFF2DFBD471B40F765AA96FD1B251C0058B867 |
| [libbluray-0.5.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.5.0.tar.bz2)   | 542 KB | D414B548FF97C081E1A2F337C0904F44E65D91A00D2EFA4A46A1ECD3DE285B4D |
| [libdvdnav-5.0.1-0-gaa3659d.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.1-0-gaa3659d.tar.gz)   | 124 KB | 574B7AF7FF52E21048AB62C0B14271E651FAAFB5D46F8EFC64DBD82FF34E162B |
| [libdvdread-5.0.0-6-gcb1ae87.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.0-6-gcb1ae87.tar.gz)   | 121 KB | D2E4200C3C5D5F812892F9C14851C94E2F707D54E7328946C6397AC999F15F17 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147B7F806EC3D007843B38E19F42A5B7C65894A57FFC297A76B0DCD5F675D76 |
| [libiconv-1.13.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.13.tar.bz2)   | 3859 KB | F29298BF34AEF55E20F79C5D658E8E5D41FE98CCB497308F75A34B927F81C82E |
| [libmfx-v2014.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libmfx-v2014.tar.bz2)   | 181 KB | DF1F19EED25BDF017EDA576F50C04E9557569EB67D91BAE19F7B197E87268508 |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | A8DE807631014615549D2356FD36641833B8288221CEA214F8A72750EFE93780 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4B4AF3ECAEE05C8875A9B113C6A2F816F06F283FB882914E57B21C0B08B67B75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74BE9FE9F85D18C45BDCBB018CEBF12C74E2234AEECB4D4C4CB92D80BDD287E2 |
| [libtool-2.4.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.bz2)   | 1665 KB | 7C2441C5B017311D51681345DC159A47654E065109E52ABA5788BE33463458BF |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420F07E4B3ABDF32BDA9F5921E9ED3F1AFDC3739098DC090150A42FD7FD |
| [libvpx-v1.3.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-v1.3.0.tar.bz2)   | 2035 KB | D3DCC8D84AF51C6C382B214397C62402E37A799E8EBCDA6F4217AEF0010451A9 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | AF5B781418BA4FFF556FA43C50086658EA8A2F31909C2B625C2CE913A1D9EB68 |
| [m4-1.4.16.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.16.tar.bz2)   | 1228 KB | 42500C1FDDD90BCB161E6B58DE931D769929C495C124112D67428A23543DB90C |
| [pkg-config-0.28.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.bz2)   | 1530 KB | DF11472DA5745FABB015B2928836FF4232C005F1551FD79C7893017239CEC977 |
| [pthreads-w32-cvs20100909.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-cvs20100909.tar.bz2)   | 259 KB | FC1AF04379AC8E307C3C3F8FB7FE3594B5D724F2DF0C59FFF1FE31479C6D50F9 |
| [x264-r2479-dd79a61.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-r2479-dd79a61.tar.gz)   | 767 KB | 7307A83085F4110F8AE690748F00B5ACB4882EC34B83EF260FEC264C018C49E9 |
| [x265_1.8.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265_1.8.tar.gz)   | 896 KB | D41A3F0CC06DFC3967F6C47F458CB30B6AAA518F86C56C147946395BFE22B6F2 |
| [yasm-1.2.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.2.0.tar.gz)   | 1402 KB | 768FFAB457B90A20A6D895C39749ADB547C1B7CB5C108E84B151A838A23CCF31 |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18D648555E4FC6F64AAD462E4EBB5A00A205617A2292C99A30FE157C1CEC1E65 |

### Version: 0.10.2
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.bz2)   | 1405 KB | 0A5AAD0E5984B954C2D211280FEC673FF61E387BD08E3F6D074C6026E4CB0AE1 |
| [automake-1.13.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.13.1.tar.bz2)   | 1578 KB | AF90A75075EA740B0A36E7B5CC73A1EBE7C5ED1DD4D0E7CD22E9033716F19C5F |
| [bzip2-1.0.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6.tar.gz)   | 776 KB | DF4E9F2299999BFB6B9EA01C2A2ED0D2B012F551253D588F014E653941602907 |
| [cmake-3.0.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.0.1.tar.gz)   | 5361 KB | EA11A8FB6679496DE4E198AB93007968FAA638663691CDF731AE2D4ED74E00C2 |
| [fdk-aac-v0.1.1-6-gbae4553.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-v0.1.1-6-gbae4553.tar.bz2)   | 1800 KB | F08584D59A02DB5FACF548AE860C64D2870DB63477F605AF763C161A1508DCBC |
| [libav-v10.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-v10.1.tar.bz2)   | 5201 KB | BC3807426D4E73FE8C245730B0DF4BA95766CF7E17E47C738EE302F73D066AC9 |
| [fontconfig-2.8.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.8.0.tar.gz)   | 1512 KB | FA2A1C6EEA654D9FCE7A4B1220F10C99CDEC848DCCAF1625C01F076B31382335 |
| [freetype-2.4.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.4.7.tar.bz2)   | 1455 KB | BA22620479954582371286268EF75E6E932C0270EE67D6797BBF3ED9D31A5D77 |
| [fribidi-0.19.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.2.tar.gz)   | 653 KB | 49CF91586E48B52FE25872FF66C1DA0DFF0DAAC2593F9F300E2AF12F44F64177 |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235E84DFE4760AD3F352590A64B7BDA1502A386C97D06229DF356426E37686 |
| [libass-0.10.0-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.10.0-1.tar.gz)   | 727 KB | A0C652F4A5C1BFD58CD47FF627FFF2DFBD471B40F765AA96FD1B251C0058B867 |
| [libbluray-0.5.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.5.0.tar.bz2)   | 542 KB | D414B548FF97C081E1A2F337C0904F44E65D91A00D2EFA4A46A1ECD3DE285B4D |
| [libdvdnav-5.0.1-0-gaa3659d.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.1-0-gaa3659d.tar.gz)   | 124 KB | 574B7AF7FF52E21048AB62C0B14271E651FAAFB5D46F8EFC64DBD82FF34E162B |
| [libdvdread-5.0.0-6-gcb1ae87.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.0-6-gcb1ae87.tar.gz)   | 121 KB | D2E4200C3C5D5F812892F9C14851C94E2F707D54E7328946C6397AC999F15F17 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147B7F806EC3D007843B38E19F42A5B7C65894A57FFC297A76B0DCD5F675D76 |
| [libiconv-1.13.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.13.tar.bz2)   | 3859 KB | F29298BF34AEF55E20F79C5D658E8E5D41FE98CCB497308F75A34B927F81C82E |
| [libmfx-v2014.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libmfx-v2014.tar.bz2)   | 181 KB | DF1F19EED25BDF017EDA576F50C04E9557569EB67D91BAE19F7B197E87268508 |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | A8DE807631014615549D2356FD36641833B8288221CEA214F8A72750EFE93780 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4B4AF3ECAEE05C8875A9B113C6A2F816F06F283FB882914E57B21C0B08B67B75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74BE9FE9F85D18C45BDCBB018CEBF12C74E2234AEECB4D4C4CB92D80BDD287E2 |
| [libtool-2.4.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.bz2)   | 1665 KB | 7C2441C5B017311D51681345DC159A47654E065109E52ABA5788BE33463458BF |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420F07E4B3ABDF32BDA9F5921E9ED3F1AFDC3739098DC090150A42FD7FD |
| [libvpx-v1.3.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-v1.3.0.tar.bz2)   | 2035 KB | D3DCC8D84AF51C6C382B214397C62402E37A799E8EBCDA6F4217AEF0010451A9 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | AF5B781418BA4FFF556FA43C50086658EA8A2F31909C2B625C2CE913A1D9EB68 |
| [m4-1.4.16.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.16.tar.bz2)   | 1228 KB | 42500C1FDDD90BCB161E6B58DE931D769929C495C124112D67428A23543DB90C |
| [pkg-config-0.28.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.bz2)   | 1530 KB | DF11472DA5745FABB015B2928836FF4232C005F1551FD79C7893017239CEC977 |
| [pthreads-w32-cvs20100909.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-cvs20100909.tar.bz2)   | 259 KB | FC1AF04379AC8E307C3C3F8FB7FE3594B5D724F2DF0C59FFF1FE31479C6D50F9 |
| [x264-r2479-dd79a61.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-r2479-dd79a61.tar.gz)   | 767 KB | 7307A83085F4110F8AE690748F00B5ACB4882EC34B83EF260FEC264C018C49E9 |
| [x265-9329-0d30d2641875-1.5.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265-9329-0d30d2641875-1.5.tar.bz2)   | 574 KB | FF9EF4C9AAE3B20497B4D1630BD89C1079A7904AC01227BA35366B9C5F9586D4 |
| [yasm-1.2.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.2.0.tar.gz)   | 1402 KB | 768FFAB457B90A20A6D895C39749ADB547C1B7CB5C108E84B151A838A23CCF31 |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18D648555E4FC6F64AAD462E4EBB5A00A205617A2292C99A30FE157C1CEC1E65 |

### Version: 0.10.1
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.bz2)   | 1405 KB | 0A5AAD0E5984B954C2D211280FEC673FF61E387BD08E3F6D074C6026E4CB0AE1 |
| [automake-1.13.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.13.1.tar.bz2)   | 1578 KB | AF90A75075EA740B0A36E7B5CC73A1EBE7C5ED1DD4D0E7CD22E9033716F19C5F |
| [bzip2-1.0.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6.tar.gz)   | 776 KB | DF4E9F2299999BFB6B9EA01C2A2ED0D2B012F551253D588F014E653941602907 |
| [cmake-3.0.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.0.1.tar.gz)   | 5361 KB | EA11A8FB6679496DE4E198AB93007968FAA638663691CDF731AE2D4ED74E00C2 |
| [fdk-aac-v0.1.1-6-gbae4553.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-v0.1.1-6-gbae4553.tar.bz2)   | 1800 KB | F08584D59A02DB5FACF548AE860C64D2870DB63477F605AF763C161A1508DCBC |
| [libav-v10.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-v10.1.tar.bz2)   | 5201 KB | BC3807426D4E73FE8C245730B0DF4BA95766CF7E17E47C738EE302F73D066AC9 |
| [fontconfig-2.8.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.8.0.tar.gz)   | 1512 KB | FA2A1C6EEA654D9FCE7A4B1220F10C99CDEC848DCCAF1625C01F076B31382335 |
| [freetype-2.4.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.4.7.tar.bz2)   | 1455 KB | BA22620479954582371286268EF75E6E932C0270EE67D6797BBF3ED9D31A5D77 |
| [fribidi-0.19.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.2.tar.gz)   | 653 KB | 49CF91586E48B52FE25872FF66C1DA0DFF0DAAC2593F9F300E2AF12F44F64177 |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235E84DFE4760AD3F352590A64B7BDA1502A386C97D06229DF356426E37686 |
| [libass-0.10.0-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.10.0-1.tar.gz)   | 727 KB | A0C652F4A5C1BFD58CD47FF627FFF2DFBD471B40F765AA96FD1B251C0058B867 |
| [libbluray-0.5.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.5.0.tar.bz2)   | 542 KB | D414B548FF97C081E1A2F337C0904F44E65D91A00D2EFA4A46A1ECD3DE285B4D |
| [libdvdnav-5.0.1-0-gaa3659d.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.1-0-gaa3659d.tar.gz)   | 124 KB | 574B7AF7FF52E21048AB62C0B14271E651FAAFB5D46F8EFC64DBD82FF34E162B |
| [libdvdread-5.0.0-6-gcb1ae87.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.0-6-gcb1ae87.tar.gz)   | 121 KB | D2E4200C3C5D5F812892F9C14851C94E2F707D54E7328946C6397AC999F15F17 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147B7F806EC3D007843B38E19F42A5B7C65894A57FFC297A76B0DCD5F675D76 |
| [libiconv-1.13.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.13.tar.bz2)   | 3859 KB | F29298BF34AEF55E20F79C5D658E8E5D41FE98CCB497308F75A34B927F81C82E |
| [libmfx-v2014.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libmfx-v2014.tar.bz2)   | 181 KB | DF1F19EED25BDF017EDA576F50C04E9557569EB67D91BAE19F7B197E87268508 |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | A8DE807631014615549D2356FD36641833B8288221CEA214F8A72750EFE93780 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4B4AF3ECAEE05C8875A9B113C6A2F816F06F283FB882914E57B21C0B08B67B75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74BE9FE9F85D18C45BDCBB018CEBF12C74E2234AEECB4D4C4CB92D80BDD287E2 |
| [libtool-2.4.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.bz2)   | 1665 KB | 7C2441C5B017311D51681345DC159A47654E065109E52ABA5788BE33463458BF |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420F07E4B3ABDF32BDA9F5921E9ED3F1AFDC3739098DC090150A42FD7FD |
| [libvpx-v1.3.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-v1.3.0.tar.bz2)   | 2035 KB | D3DCC8D84AF51C6C382B214397C62402E37A799E8EBCDA6F4217AEF0010451A9 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | AF5B781418BA4FFF556FA43C50086658EA8A2F31909C2B625C2CE913A1D9EB68 |
| [m4-1.4.16.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.16.tar.bz2)   | 1228 KB | 42500C1FDDD90BCB161E6B58DE931D769929C495C124112D67428A23543DB90C |
| [pkg-config-0.28.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.bz2)   | 1530 KB | DF11472DA5745FABB015B2928836FF4232C005F1551FD79C7893017239CEC977 |
| [pthreads-w32-cvs20100909.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-cvs20100909.tar.bz2)   | 259 KB | FC1AF04379AC8E307C3C3F8FB7FE3594B5D724F2DF0C59FFF1FE31479C6D50F9 |
| [x264-r2479-dd79a61.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-r2479-dd79a61.tar.gz)   | 767 KB | 7307A83085F4110F8AE690748F00B5ACB4882EC34B83EF260FEC264C018C49E9 |
| [x265-9329-0d30d2641875-1.5.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265-9329-0d30d2641875-1.5.tar.bz2)   | 574 KB | FF9EF4C9AAE3B20497B4D1630BD89C1079A7904AC01227BA35366B9C5F9586D4 |
| [yasm-1.2.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.2.0.tar.gz)   | 1402 KB | 768FFAB457B90A20A6D895C39749ADB547C1B7CB5C108E84B151A838A23CCF31 |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18D648555E4FC6F64AAD462E4EBB5A00A205617A2292C99A30FE157C1CEC1E65 |

### Version: 0.10.0
| Filename | Filesize | SHA256 |
| ------------- | ------------- | ------------- |
| [autoconf-2.69.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/autoconf-2.69.tar.bz2)   | 1405 KB | 0A5AAD0E5984B954C2D211280FEC673FF61E387BD08E3F6D074C6026E4CB0AE1 |
| [automake-1.13.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/automake-1.13.1.tar.bz2)   | 1578 KB | AF90A75075EA740B0A36E7B5CC73A1EBE7C5ED1DD4D0E7CD22E9033716F19C5F |
| [bzip2-1.0.6.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/bzip2-1.0.6.tar.gz)   | 776 KB | DF4E9F2299999BFB6B9EA01C2A2ED0D2B012F551253D588F014E653941602907 |
| [cmake-3.0.1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/cmake-3.0.1.tar.gz)   | 5361 KB | EA11A8FB6679496DE4E198AB93007968FAA638663691CDF731AE2D4ED74E00C2 |
| [fdk-aac-v0.1.1-6-gbae4553.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fdk-aac-v0.1.1-6-gbae4553.tar.bz2)   | 1800 KB | F08584D59A02DB5FACF548AE860C64D2870DB63477F605AF763C161A1508DCBC |
| [libav-v10.1.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libav-v10.1.tar.bz2)   | 5201 KB | BC3807426D4E73FE8C245730B0DF4BA95766CF7E17E47C738EE302F73D066AC9 |
| [fontconfig-2.8.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fontconfig-2.8.0.tar.gz)   | 1512 KB | FA2A1C6EEA654D9FCE7A4B1220F10C99CDEC848DCCAF1625C01F076B31382335 |
| [freetype-2.4.7.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/freetype-2.4.7.tar.bz2)   | 1455 KB | BA22620479954582371286268EF75E6E932C0270EE67D6797BBF3ED9D31A5D77 |
| [fribidi-0.19.2.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/fribidi-0.19.2.tar.gz)   | 653 KB | 49CF91586E48B52FE25872FF66C1DA0DFF0DAAC2593F9F300E2AF12F44F64177 |
| [lame-3.98.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/lame-3.98.tar.gz)   | 1378 KB | 40235E84DFE4760AD3F352590A64B7BDA1502A386C97D06229DF356426E37686 |
| [libass-0.10.0-1.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libass-0.10.0-1.tar.gz)   | 727 KB | A0C652F4A5C1BFD58CD47FF627FFF2DFBD471B40F765AA96FD1B251C0058B867 |
| [libbluray-0.5.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libbluray-0.5.0.tar.bz2)   | 542 KB | D414B548FF97C081E1A2F337C0904F44E65D91A00D2EFA4A46A1ECD3DE285B4D |
| [libdvdnav-5.0.1-0-gaa3659d.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdnav-5.0.1-0-gaa3659d.tar.gz)   | 124 KB | 574B7AF7FF52E21048AB62C0B14271E651FAAFB5D46F8EFC64DBD82FF34E162B |
| [libdvdread-5.0.0-6-gcb1ae87.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libdvdread-5.0.0-6-gcb1ae87.tar.gz)   | 121 KB | D2E4200C3C5D5F812892F9C14851C94E2F707D54E7328946C6397AC999F15F17 |
| [mingw-libgnurx-2.5.1-src.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/mingw-libgnurx-2.5.1-src.tar.gz)   | 122 KB | 7147B7F806EC3D007843B38E19F42A5B7C65894A57FFC297A76B0DCD5F675D76 |
| [libiconv-1.13.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libiconv-1.13.tar.bz2)   | 3859 KB | F29298BF34AEF55E20F79C5D658E8E5D41FE98CCB497308F75A34B927F81C82E |
| [libmfx-v2014.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libmfx-v2014.tar.bz2)   | 181 KB | DF1F19EED25BDF017EDA576F50C04E9557569EB67D91BAE19F7B197E87268508 |
| [libogg-1.3.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libogg-1.3.0.tar.gz)   | 415 KB | A8DE807631014615549D2356FD36641833B8288221CEA214F8A72750EFE93780 |
| [libsamplerate-0.1.4.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libsamplerate-0.1.4.tar.gz)   | 4159 KB | 4B4AF3ECAEE05C8875A9B113C6A2F816F06F283FB882914E57B21C0B08B67B75 |
| [libtheora-1.1.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtheora-1.1.0.tar.bz2)   | 1743 KB | 74BE9FE9F85D18C45BDCBB018CEBF12C74E2234AEECB4D4C4CB92D80BDD287E2 |
| [libtool-2.4.2.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libtool-2.4.2.tar.bz2)   | 1665 KB | 7C2441C5B017311D51681345DC159A47654E065109E52ABA5788BE33463458BF |
| [libvorbis-aotuv_b6.03.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvorbis-aotuv_b6.03.tar.bz2)   | 1221 KB | 95455420F07E4B3ABDF32BDA9F5921E9ED3F1AFDC3739098DC090150A42FD7FD |
| [libvpx-v1.3.0.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libvpx-v1.3.0.tar.bz2)   | 2035 KB | D3DCC8D84AF51C6C382B214397C62402E37A799E8EBCDA6F4217AEF0010451A9 |
| [libxml2-2.7.7.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/libxml2-2.7.7.tar.gz)   | 4754 KB | AF5B781418BA4FFF556FA43C50086658EA8A2F31909C2B625C2CE913A1D9EB68 |
| [m4-1.4.16.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/m4-1.4.16.tar.bz2)   | 1228 KB | 42500C1FDDD90BCB161E6B58DE931D769929C495C124112D67428A23543DB90C |
| [pkg-config-0.28.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pkg-config-0.28.tar.bz2)   | 1530 KB | DF11472DA5745FABB015B2928836FF4232C005F1551FD79C7893017239CEC977 |
| [pthreads-w32-cvs20100909.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/pthreads-w32-cvs20100909.tar.bz2)   | 259 KB | FC1AF04379AC8E307C3C3F8FB7FE3594B5D724F2DF0C59FFF1FE31479C6D50F9 |
| [x264-r2479-dd79a61.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x264-r2479-dd79a61.tar.gz)   | 767 KB | 7307A83085F4110F8AE690748F00B5ACB4882EC34B83EF260FEC264C018C49E9 |
| [x265-8768-5e604833c5aa-1.4.tar.bz2](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/x265-8768-5e604833c5aa-1.4.tar.bz2)   | 548 KB | 7E7F5F2883CCD39DD0E26C7F3EF3C9F80234D669E29811016D8993987D47AB92 |
| [yasm-1.2.0.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/yasm-1.2.0.tar.gz)   | 1402 KB | 768FFAB457B90A20A6D895C39749ADB547C1B7CB5C108E84B151A838A23CCF31 |
| [zlib-1.2.3.tar.gz](https://github.com/HandBrake/HandBrake-contribs/releases/download/contribs/zlib-1.2.3.tar.gz)   | 490 KB | 18D648555E4FC6F64AAD462E4EBB5A00A205617A2292C99A30FE157C1CEC1E65 |

