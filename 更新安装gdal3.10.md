# 更新安装gdal3.10

## 版本依赖关系

proj6+

sqlite3 3.11+（proj使用）

libwebp-devel 1.4.0+

libtiff-devel（proj使用,yum install libtiff-devel ）

openssl-devel(cmake使用 yum install openssl-devel)

appache ant(yum 安装 yum install ant)

swig（yum 安装  yum install swig）

## 环境准备

本次更新是在centos7上进行，需要执行一些列前置依赖安装

```shell
yum install -y libwebp-devel libtiff-devel openssl-devel ant swig zlib-devel libwebp
```



## 下载地址

| 软件    | 版本  | 下载地址                                                     |
| ------- | ----- | ------------------------------------------------------------ |
| cmake   | 3.31  | https://github.com/Kitware/CMake/releases/download/v3.31.0/cmake-3.31.0.tar.gz |
| sqlite3 | 3.44  | https://www.sqlite.org/2023/sqlite-autoconf-3440000.tar.gz   |
| proj    | 8.10  | https://download.osgeo.org/proj/proj-8.1.0.tar.gz            |
| netCDF  | 4.9.2 | https://downloads.unidata.ucar.edu/netcdf-c/4.9.2/netcdf-c-4.9.2.tar.gz |
| gdal    | 3.10  | http://download.osgeo.org/gdal/CURRENT/gdal-3.10.0.tar.gz    |

## 安装步骤

### 安装sqlite3

默认安装在`/usr/local/sqlite3`

```shell
# 下载
wget -c -P /gdal https://www.sqlite.org/2023/sqlite-autoconf-3440000.tar.gz
# 解压
tar -xvzf sqlite-autoconf-3440000.tar.gz
# 安装
./configure --prefix=/usr/local/sqlite3
make
make install

```

```shell
#查看sqlite3版本
sqlite3 --version
3.44.0 2023-11-01 11:23:50 17129ba1ff7f0daf37100ee82d507aef7827cf38de1866e2633096ae6ad81301 (64-bit)

```

由于centos7自带旧版本sqlite3，一般为3.7，在安装proj时会提醒`Requested 'sqlite3 >= 3.11' but version of SQLite is 3.7.17`，需要将centos7旧版本的`/usr/bin/sqlite3` 替换为安装的新版本

```shell
## 更改旧的sqlite3
[root@djangoServer ~]# mv /usr/bin/sqlite3  /usr/bin/sqlite3_old
 
## 软链接将新的sqlite3设置到/usr/bin目录下
[root@djangoServer ~]# ln -s /usr/local/sqlite3/bin/sqlite3   /usr/bin/sqlite3

```

更新`/etc/profile`

```shell
vim /etc/profile

#以下为编辑内容
export SQLITE_HOME=/usr/local/sqlite3
export PATH=$SQLTIE_HOME/bin:${PATH}
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}
export PKG_CONFIG_PATH=$SQLITE_HOME/lib/pkgconfig:$PKG_CONFIG_PATH

#更新变量
source /etc/profile
```

### 安装proj

```shell
# 解压
tar -xvzf proj-8.1.0.tar.gz
# 安装
./configure
make
make check
make install
```

### 安装netCDF

```shell
# 解压
tar -xvzf netcdf-c-4.9.2.tar.gz
# 安装
./configure --disable-hdf5
make
make install
```

### 安装cmake

```shell
# 解压
tar -zxvf cmake-3.31.0.tar.gz
# 安装
./bootstrap
make
make install
```

### 安装gcc、g++ 9以上

安装教程：[gcc升级（含命令行升级、手动升级两种方式）](https://blog.csdn.net/ym5209999/article/details/142355493)

### 安装gdal 

默认安装在`/usr/local/bin` 和`/usr/local/lib`上，如果想要修改安装路径，在 cmake 时加上`-DCMAKE_INSTALL_PREFIX=$HOME/install-gdal-path`参数即可，如`cmake ..  -DCMAKE_INSTALL_PREFIX=/opt/gdal`，注意修改后，需要将环境变量的值同步修改 

```shell
# 解压
tar -xvzf gdal-3.10.0.tar.gz
# 编译安装
cd /gdal/gdal-3.10.0
# 创建安装路径
mkdir build
cd build
#需要指定gcc、g++的版本为9以上
cmake .. -D CMAKE_C_COMPILER=/opt/rh/devtoolset-9/root/usr/bin/gcc -D CMAKE_CXX_COMPILER=/opt/rh/devtoolset-9/root/usr/bin/g++ -D -DCMAKE_BUILD_TYPE=Release 
# DCMAKE_BUILD_TYPE=Release 默认写法，提升编译效率的
# 执行完成无误的输出应该是：
# -- Configuring done
# -- Generating done
# -- Build files have been written to: /root/gdal-3.10.0/gdal-3.10.0/build
# 并且没有任何报错

#正式编译
cmake --build .
#中间有爆红不用管，只要结尾处100%的地方没有报错没有爆红就行

# 安装
cmake --build . --target install
# 没有报错就行
-- Install configuration: "Release"
-- Installing: /usr/local/lib64/jni/libgdalalljni.so
-- Set non-toolchain portion of runtime path of "/usr/local/lib64/jni/libgdalalljni.so" to ""
-- Installing: /usr/local/share/java/gdal-3.10.0.jar
-- Installing: /usr/local/share/java/gdal-3.10.0-javadoc.jar
-- Installing: /usr/local/share/java/gdal-3.10.0-sources.jar
-- Installing: /usr/local/share/java/gdal-3.10.0.pom
-- Installing: /usr/local/bin/gdalinfo
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdalinfo" to ""
-- Installing: /usr/local/bin/gdalbuildvrt
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdalbuildvrt" to ""
-- Installing: /usr/local/bin/gdaladdo
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdaladdo" to ""
-- Installing: /usr/local/bin/gdal_grid
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdal_grid" to ""
-- Installing: /usr/local/bin/gdal_translate
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdal_translate" to ""
-- Installing: /usr/local/bin/gdal_rasterize
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdal_rasterize" to ""
-- Installing: /usr/local/bin/gdalsrsinfo
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdalsrsinfo" to ""
-- Installing: /usr/local/bin/gdalenhance
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdalenhance" to ""
-- Installing: /usr/local/bin/gdalmanage
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdalmanage" to ""
-- Installing: /usr/local/bin/gdaltransform
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdaltransform" to ""
-- Installing: /usr/local/bin/gdaltindex
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdaltindex" to ""
-- Installing: /usr/local/bin/gdaldem
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdaldem" to ""
-- Installing: /usr/local/bin/gdal_create
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdal_create" to ""
-- Installing: /usr/local/bin/gdal_viewshed
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdal_viewshed" to ""
-- Installing: /usr/local/bin/nearblack
-- Set non-toolchain portion of runtime path of "/usr/local/bin/nearblack" to ""
-- Installing: /usr/local/bin/ogrlineref
-- Set non-toolchain portion of runtime path of "/usr/local/bin/ogrlineref" to ""
-- Installing: /usr/local/bin/ogrtindex
-- Set non-toolchain portion of runtime path of "/usr/local/bin/ogrtindex" to ""
-- Installing: /usr/local/bin/gdalwarp
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdalwarp" to ""
-- Installing: /usr/local/bin/gdal_contour
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdal_contour" to ""
-- Installing: /usr/local/bin/gdallocationinfo
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdallocationinfo" to ""
-- Installing: /usr/local/bin/gdal_footprint
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdal_footprint" to ""
-- Installing: /usr/local/bin/ogrinfo
-- Set non-toolchain portion of runtime path of "/usr/local/bin/ogrinfo" to ""
-- Installing: /usr/local/bin/ogr2ogr
-- Set non-toolchain portion of runtime path of "/usr/local/bin/ogr2ogr" to ""
-- Installing: /usr/local/bin/gdalmdiminfo
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdalmdiminfo" to ""
-- Installing: /usr/local/bin/gdalmdimtranslate
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gdalmdimtranslate" to ""
-- Installing: /usr/local/bin/sozip
-- Set non-toolchain portion of runtime path of "/usr/local/bin/sozip" to ""
-- Installing: /usr/local/bin/gnmanalyse
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gnmanalyse" to ""
-- Installing: /usr/local/bin/gnmmanage
-- Set non-toolchain portion of runtime path of "/usr/local/bin/gnmmanage" to ""
-- Installing /usr/local/share/bash-completion/completions/gdalinfo
-- Installing /usr/local/share/bash-completion/completions/gdal2tiles.py
-- Installing /usr/local/share/bash-completion/completions/gdal2xyz.py
-- Installing /usr/local/share/bash-completion/completions/gdaladdo
-- Installing /usr/local/share/bash-completion/completions/gdalbuildvrt
-- Installing /usr/local/share/bash-completion/completions/gdal_calc.py
-- Installing /usr/local/share/bash-completion/completions/gdalchksum.py
-- Installing /usr/local/share/bash-completion/completions/gdalcompare.py
-- Installing /usr/local/share/bash-completion/completions/gdal-config
-- Installing /usr/local/share/bash-completion/completions/gdal_contour
-- Installing /usr/local/share/bash-completion/completions/gdaldem
-- Installing /usr/local/share/bash-completion/completions/gdal_edit.py
-- Installing /usr/local/share/bash-completion/completions/gdalenhance
-- Installing /usr/local/share/bash-completion/completions/gdal_fillnodata.py
-- Installing /usr/local/share/bash-completion/completions/gdal_grid
-- Installing /usr/local/share/bash-completion/completions/gdalident.py
-- Installing /usr/local/share/bash-completion/completions/gdalimport.py
-- Installing /usr/local/share/bash-completion/completions/gdallocationinfo
-- Installing /usr/local/share/bash-completion/completions/gdalmanage
-- Installing /usr/local/share/bash-completion/completions/gdal_merge.py
-- Installing /usr/local/share/bash-completion/completions/gdalmove.py
-- Installing /usr/local/share/bash-completion/completions/gdal_polygonize.py
-- Installing /usr/local/share/bash-completion/completions/gdal_proximity.py
-- Installing /usr/local/share/bash-completion/completions/gdal_rasterize
-- Installing /usr/local/share/bash-completion/completions/gdal_retile.py
-- Installing /usr/local/share/bash-completion/completions/gdal_sieve.py
-- Installing /usr/local/share/bash-completion/completions/gdalsrsinfo
-- Installing /usr/local/share/bash-completion/completions/gdaltindex
-- Installing /usr/local/share/bash-completion/completions/gdaltransform
-- Installing /usr/local/share/bash-completion/completions/gdal_translate
-- Installing /usr/local/share/bash-completion/completions/gdalwarp
-- Installing /usr/local/share/bash-completion/completions/ogr2ogr
-- Installing /usr/local/share/bash-completion/completions/ogrinfo
-- Installing /usr/local/share/bash-completion/completions/ogrlineref
-- Installing /usr/local/share/bash-completion/completions/ogrmerge.py
-- Installing /usr/local/share/bash-completion/completions/ogrtindex
-- Installing /usr/local/share/bash-completion/completions/gdal_viewshed
-- Installing /usr/local/share/bash-completion/completions/gdal_create
-- Up-to-date: /usr/local/share/man/man1
-- Up-to-date: /usr/local/share/man/man1/ogrtindex.1
-- Up-to-date: /usr/local/share/man/man1/gdal_footprint.1
-- Up-to-date: /usr/local/share/man/man1/ogr_layer_algebra.1
-- Up-to-date: /usr/local/share/man/man1/gnmmanage.1
-- Up-to-date: /usr/local/share/man/man1/gdalmdiminfo.1
-- Up-to-date: /usr/local/share/man/man1/gdal_create.1
-- Up-to-date: /usr/local/share/man/man1/gnmanalyse.1
-- Up-to-date: /usr/local/share/man/man1/gdal_grid.1
-- Up-to-date: /usr/local/share/man/man1/rgb2pct.1
-- Up-to-date: /usr/local/share/man/man1/sozip.1
-- Up-to-date: /usr/local/share/man/man1/gdal_contour.1
-- Up-to-date: /usr/local/share/man/man1/gdalmdimtranslate.1
-- Up-to-date: /usr/local/share/man/man1/gdaladdo.1
-- Up-to-date: /usr/local/share/man/man1/gdalinfo.1
-- Up-to-date: /usr/local/share/man/man1/gdal_edit.1
-- Up-to-date: /usr/local/share/man/man1/ogrinfo.1
-- Up-to-date: /usr/local/share/man/man1/gdal_rasterize.1
-- Up-to-date: /usr/local/share/man/man1/gdal_calc.1
-- Up-to-date: /usr/local/share/man/man1/gdal_retile.1
-- Up-to-date: /usr/local/share/man/man1/gdaldem.1
-- Up-to-date: /usr/local/share/man/man1/gdal_polygonize.1
-- Up-to-date: /usr/local/share/man/man1/gdal2tiles.1
-- Up-to-date: /usr/local/share/man/man1/gdal_viewshed.1
-- Up-to-date: /usr/local/share/man/man1/ogr2ogr.1
-- Up-to-date: /usr/local/share/man/man1/gdal_pansharpen.1
-- Up-to-date: /usr/local/share/man/man1/gdal_proximity.1
-- Up-to-date: /usr/local/share/man/man1/nearblack.1
-- Up-to-date: /usr/local/share/man/man1/gdalmove.1
-- Up-to-date: /usr/local/share/man/man1/gdal-config.1
-- Up-to-date: /usr/local/share/man/man1/gdallocationinfo.1
-- Up-to-date: /usr/local/share/man/man1/gdalcompare.1
-- Up-to-date: /usr/local/share/man/man1/gdalwarp.1
-- Up-to-date: /usr/local/share/man/man1/gdal_merge.1
-- Up-to-date: /usr/local/share/man/man1/gdaltransform.1
-- Up-to-date: /usr/local/share/man/man1/gdalsrsinfo.1
-- Up-to-date: /usr/local/share/man/man1/gdalmanage.1
-- Up-to-date: /usr/local/share/man/man1/gdalbuildvrt.1
-- Up-to-date: /usr/local/share/man/man1/ogrmerge.1
-- Up-to-date: /usr/local/share/man/man1/gdal_sieve.1
-- Up-to-date: /usr/local/share/man/man1/gdaltindex.1
-- Up-to-date: /usr/local/share/man/man1/gdal_fillnodata.1
-- Up-to-date: /usr/local/share/man/man1/gdal_translate.1
-- Up-to-date: /usr/local/share/man/man1/pct2rgb.1
-- Up-to-date: /usr/local/share/man/man1/ogrlineref.1
-- Up-to-date: /usr/local/lib64/gdalplugins/drivers.ini
-- Installing: /usr/local/lib64/libgdal.so.36.3.10.0
-- Up-to-date: /usr/local/lib64/libgdal.so.36
-- Set non-toolchain portion of runtime path of "/usr/local/lib64/libgdal.so.36.3.10.0" to ""
-- Up-to-date: /usr/local/lib64/libgdal.so
-- Up-to-date: /usr/local/include/cpl_atomic_ops.h
-- Up-to-date: /usr/local/include/cpl_auto_close.h
-- Up-to-date: /usr/local/include/cpl_compressor.h
-- Up-to-date: /usr/local/include/cpl_config_extras.h
-- Up-to-date: /usr/local/include/cpl_conv.h
-- Up-to-date: /usr/local/include/cpl_csv.h
-- Up-to-date: /usr/local/include/cpl_error.h
-- Up-to-date: /usr/local/include/cpl_hash_set.h
-- Up-to-date: /usr/local/include/cpl_http.h
-- Up-to-date: /usr/local/include/cpl_json.h
-- Up-to-date: /usr/local/include/cplkeywordparser.h
-- Up-to-date: /usr/local/include/cpl_list.h
-- Up-to-date: /usr/local/include/cpl_minixml.h
-- Up-to-date: /usr/local/include/cpl_multiproc.h
-- Up-to-date: /usr/local/include/cpl_port.h
-- Up-to-date: /usr/local/include/cpl_progress.h
-- Up-to-date: /usr/local/include/cpl_quad_tree.h
-- Up-to-date: /usr/local/include/cpl_spawn.h
-- Up-to-date: /usr/local/include/cpl_string.h
-- Up-to-date: /usr/local/include/cpl_time.h
-- Up-to-date: /usr/local/include/cpl_vsi.h
-- Up-to-date: /usr/local/include/cpl_vsi_error.h
-- Up-to-date: /usr/local/include/cpl_vsi_virtual.h
-- Up-to-date: /usr/local/include/cpl_virtualmem.h
-- Up-to-date: /usr/local/include/gdal_csv.h
-- Up-to-date: /usr/local/include/gdal_alg.h
-- Up-to-date: /usr/local/include/gdal_alg_priv.h
-- Up-to-date: /usr/local/include/gdalgrid.h
-- Up-to-date: /usr/local/include/gdalgrid_priv.h
-- Up-to-date: /usr/local/include/gdalwarper.h
-- Up-to-date: /usr/local/include/gdal_simplesurf.h
-- Up-to-date: /usr/local/include/gdalpansharpen.h
-- Up-to-date: /usr/local/include/ogr_api.h
-- Up-to-date: /usr/local/include/ogr_recordbatch.h
-- Up-to-date: /usr/local/include/ogr_core.h
-- Up-to-date: /usr/local/include/ogr_feature.h
-- Up-to-date: /usr/local/include/ogr_featurestyle.h
-- Up-to-date: /usr/local/include/ogr_geocoding.h
-- Up-to-date: /usr/local/include/ogr_geometry.h
-- Up-to-date: /usr/local/include/ogr_geomcoordinateprecision.h
-- Up-to-date: /usr/local/include/ogr_p.h
-- Up-to-date: /usr/local/include/ogr_spatialref.h
-- Up-to-date: /usr/local/include/ogr_swq.h
-- Up-to-date: /usr/local/include/ogr_srs_api.h
-- Up-to-date: /usr/local/include/ogrsf_frmts.h
-- Up-to-date: /usr/local/include/gnm.h
-- Up-to-date: /usr/local/include/gnm_api.h
-- Up-to-date: /usr/local/include/gnmgraph.h
-- Up-to-date: /usr/local/include/memdataset.h
-- Up-to-date: /usr/local/include/vrtdataset.h
-- Up-to-date: /usr/local/include/gdal_vrt.h
-- Installing: /usr/local/include/gdal_version.h
-- Up-to-date: /usr/local/include/gdal.h
-- Up-to-date: /usr/local/include/gdaljp2metadata.h
-- Up-to-date: /usr/local/include/gdaljp2abstractdataset.h
-- Up-to-date: /usr/local/include/gdal_frmts.h
-- Up-to-date: /usr/local/include/gdal_pam.h
-- Up-to-date: /usr/local/include/gdal_priv.h
-- Up-to-date: /usr/local/include/gdal_proxy.h
-- Up-to-date: /usr/local/include/gdal_rat.h
-- Up-to-date: /usr/local/include/gdalcachedpixelaccessor.h
-- Up-to-date: /usr/local/include/rawdataset.h
-- Up-to-date: /usr/local/include/gdalgeorefpamdataset.h
-- Up-to-date: /usr/local/include/gdal_mdreader.h
-- Up-to-date: /usr/local/include/gdalsubdatasetinfo.h
-- Up-to-date: /usr/local/include/gdal_utils.h
-- Installing: /usr/local/include/cpl_config.h
-- Up-to-date: /usr/local/share/gdal/LICENSE.TXT
-- Up-to-date: /usr/local/share/gdal/cubewerx_extra.wkt
-- Up-to-date: /usr/local/share/gdal/ecw_cs.wkt
-- Up-to-date: /usr/local/share/gdal/epsg.wkt
-- Up-to-date: /usr/local/share/gdal/esri_StatePlane_extra.wkt
-- Up-to-date: /usr/local/share/gdal/ozi_datum.csv
-- Up-to-date: /usr/local/share/gdal/ozi_ellips.csv
-- Up-to-date: /usr/local/share/gdal/pci_datum.txt
-- Up-to-date: /usr/local/share/gdal/pci_ellips.txt
-- Up-to-date: /usr/local/share/gdal/stateplane.csv
-- Up-to-date: /usr/local/share/gdal/gdalvrt.xsd
-- Up-to-date: /usr/local/share/gdal/gdaltileindex.xsd
-- Up-to-date: /usr/local/share/gdal/nitf_spec.xml
-- Up-to-date: /usr/local/share/gdal/nitf_spec.xsd
-- Up-to-date: /usr/local/share/gdal/gt_datum.csv
-- Up-to-date: /usr/local/share/gdal/gt_ellips.csv
-- Up-to-date: /usr/local/share/gdal/pds4_template.xml
-- Up-to-date: /usr/local/share/gdal/vicar.json
-- Up-to-date: /usr/local/share/gdal/grib2_table_versions.csv
-- Up-to-date: /usr/local/share/gdal/grib2_center.csv
-- Up-to-date: /usr/local/share/gdal/grib2_process.csv
-- Up-to-date: /usr/local/share/gdal/grib2_subcenter.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_0.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_13.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_14.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_15.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_16.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_17.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_18.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_190.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_191.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_19.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_1.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_20.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_21.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_2.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_3.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_4.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_5.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_6.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_0_7.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_10_0.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_10_191.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_10_1.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_10_2.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_10_3.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_10_4.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_1_0.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_1_1.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_1_2.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_20_0.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_20_1.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_20_2.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_2_0.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_2_3.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_2_4.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_2_5.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_2_6.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_3_0.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_3_1.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_3_2.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_3_3.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_3_4.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_3_5.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_3_6.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_0.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_10.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_1.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_2.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_3.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_4.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_5.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_6.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_7.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_8.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_4_9.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_local_Canada.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_local_HPC.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_local_index.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_local_MRMS.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_local_NCEP.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_2_local_NDFD.csv
-- Up-to-date: /usr/local/share/gdal/grib2_table_4_5.csv
-- Up-to-date: /usr/local/share/gdal/pdfcomposition.xsd
-- Up-to-date: /usr/local/share/gdal/netcdf_config.xsd
-- Up-to-date: /usr/local/share/gdal/ogrvrt.xsd
-- Up-to-date: /usr/local/share/gdal/gfs.xsd
-- Up-to-date: /usr/local/share/gdal/gml_registry.xml
-- Up-to-date: /usr/local/share/gdal/gml_registry.xsd
-- Up-to-date: /usr/local/share/gdal/inspire_cp_BasicPropertyUnit.gfs
-- Up-to-date: /usr/local/share/gdal/inspire_cp_CadastralBoundary.gfs
-- Up-to-date: /usr/local/share/gdal/inspire_cp_CadastralParcel.gfs
-- Up-to-date: /usr/local/share/gdal/inspire_cp_CadastralZoning.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_AdmArea.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_AdmBdry.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_AdmPt.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_BldA.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_BldL.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_Cntr.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_CommBdry.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_CommPt.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_Cstline.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_ElevPt.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_GCP.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_LeveeEdge.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_RailCL.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_RdASL.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_RdArea.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_RdCompt.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_RdEdg.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_RdMgtBdry.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_RdSgmtA.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_RvrMgtBdry.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_SBAPt.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_SBArea.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_SBBdry.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_WA.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_WL.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_WStrA.gfs
-- Up-to-date: /usr/local/share/gdal/jpfgdgml_WStrL.gfs
-- Up-to-date: /usr/local/share/gdal/ruian_vf_ob_v1.gfs
-- Up-to-date: /usr/local/share/gdal/ruian_vf_st_uvoh_v1.gfs
-- Up-to-date: /usr/local/share/gdal/ruian_vf_st_v1.gfs
-- Up-to-date: /usr/local/share/gdal/ruian_vf_v1.gfs
-- Up-to-date: /usr/local/share/gdal/LICENSE.TXT
-- Up-to-date: /usr/local/share/gdal/seed_2d.dgn
-- Up-to-date: /usr/local/share/gdal/seed_3d.dgn
-- Up-to-date: /usr/local/share/gdal/s57agencies.csv
-- Up-to-date: /usr/local/share/gdal/s57attributes.csv
-- Up-to-date: /usr/local/share/gdal/s57expectedinput.csv
-- Up-to-date: /usr/local/share/gdal/s57objectclasses.csv
-- Up-to-date: /usr/local/share/gdal/header.dxf
-- Up-to-date: /usr/local/share/gdal/trailer.dxf
-- Up-to-date: /usr/local/share/gdal/LICENSE.TXT
-- Up-to-date: /usr/local/share/gdal/default.rsc
-- Up-to-date: /usr/local/share/gdal/vdv452.xml
-- Up-to-date: /usr/local/share/gdal/vdv452.xsd
-- Up-to-date: /usr/local/share/gdal/MM_m_idofic.csv
-- Up-to-date: /usr/local/share/gdal/osmconf.ini
-- Up-to-date: /usr/local/share/gdal/tms_LINZAntarticaMapTileGrid.json
-- Up-to-date: /usr/local/share/gdal/tms_MapML_APSTILE.json
-- Up-to-date: /usr/local/share/gdal/tms_MapML_CBMTILE.json
-- Up-to-date: /usr/local/share/gdal/tms_NZTM2000.json
-- Up-to-date: /usr/local/share/gdal/gdalinfo_output.schema.json
-- Up-to-date: /usr/local/share/gdal/gdalmdiminfo_output.schema.json
-- Up-to-date: /usr/local/share/gdal/ogrinfo_output.schema.json
-- Up-to-date: /usr/local/share/gdal/LICENSE.TXT
-- Up-to-date: /usr/local/share/gdal/GDALLogoBW.svg
-- Up-to-date: /usr/local/share/gdal/GDALLogoColor.svg
-- Up-to-date: /usr/local/share/gdal/GDALLogoGS.svg
-- Up-to-date: /usr/local/share/gdal/gdalicon.png
-- Installing: /usr/local/lib64/cmake/gdal/GDAL-targets.cmake
-- Installing: /usr/local/lib64/cmake/gdal/GDAL-targets-release.cmake
-- Installing: /usr/local/lib64/cmake/gdal/GDALConfigVersion.cmake
-- Installing: /usr/local/lib64/cmake/gdal/GDALConfig.cmake
-- Installing: /usr/local/bin/gdal-config
-- Installing: /usr/local/lib64/pkgconfig/gdal.pc

```

- 编写环境变量

  如果修改安装位置，需要将`PATH`、`LD_LIBRARY_PATH`的值同步修改为对应的值，如，修改安装位置在`/opt/gdal`

  ```shell
  export PATH=$PATH:/opt/gdal/bin
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/gdal/lib
  ```

  默认如下：

```shell
vim ~/.bashrc 
# 在export PATH下一行添加，依赖的动态库和静态库添加到LD_LIBRARY_PATH环境变量中去
export PATH=$PATH:/usr/local/bin
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
# 使环境变量生效
source ~/.bashrc
# 查看GDAL版本信息
gdalinfo --version 
```

### 添加Java gdal配置

进入 `<gdal-dir>\build\swig\java` ,如`/root/gdal-3.10/gdal-3.10.0/build/swig/java`

将编译好的动态库 `libgdalalljni.so` 和`gdal.jar`放到`/usr/local/jdk1.8.0_192/jre/lib/ext`
![image-20241121151954525](更新安装gdal3.10.assets/image-20241121151954525.png)

```shell
#复制
cp -rf gdal.jar /usr/local/jdk1.8.0_192/jre/lib/ext
cp -rf libgdalalljni.so /usr/local/jdk1.8.0_192/jre/lib/ext
```

## 参考教程

[CentOS安装GDAL](https://juejin.cn/post/7375030479496773642)

[从头安装gdal库（Linux环境下的Python版）](https://blog.csdn.net/stone_tigerLI/article/details/128693870)

[Centos7升级SQLite3](https://blog.csdn.net/weixin_46744807/article/details/141425358)

[Ubuntu下使用CMake编译安装GDAL3.6.1（3.8.4）、链接Java（Java21）、加入FileGDB驱动](https://blog.csdn.net/m0_53928179/article/details/133932255)

[Building gdal on Mac OS X](https://baremaps.apache.org/documentation/additional-examples/gdal-macos/)