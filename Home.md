[[PageOutline]]

# 目标 #

通过一个简单的示例，说明使用PWorks快速开发一个基于Restful的Web Service API

# 示例说明 #
给出一个数列，分别计算该数列的:
1. 最大值 max
2. 最小值 min
3. 平均值 avg
4. 合计值 sum
5. 数列长度 count

对于数列中存在的非数值成员，输出警告信息

如果数列中没有任何有效的数值，或者没有给出数列参数，则输出错误信息

= 代码实现及说明 =

1. 代码目录结构如下：
{{{
\
|— index.php
|— .htaccess
|— config.inc.php
|— pworks.inc.php
|— pworks.xml
|— action\
               |— StatAction.class.php
}}}

2. 入口脚本 \index.php 的用处是：
 i. 加载pworks库
 i. 进一步加载各项配置文件  \pworks.inc.php
 i. 加载应用级的配置文件  \pworks.xml
 i. 根据请求，执行相应的action \action\*Action.class.php

该文件的具体内容如下：
{{{#!php
<?php
// ~~~ start ~~~
// 可选，此行在开发阶段，有助于显示更多的错误信息
error_reporting(E_ALL);

// 接下来的两行，是必须的，指定了pworks框架需要的各种常量
// 具体的常量设置，参考 pworks.inc.php内的注释
define('APP_ROOT', dirname(__FILE__));
define('PWORKS_CONFIG_FILE_PATH', APP_ROOT . '/pworks.inc.php');

// 此行可选，但建议保留，方便在开发过程中，添加应用级的设置
require_once('config.inc.php');

// 下面的设置用于完善php的include_path,
// 如果在php.ini文件中已经设置完整的include_path，则下面的内容可以省略
set_include_path(get_include_path()
. PATH_SEPARATOR . '/usr/lib/php/pear'
. PATH_SEPARATOR . APP_ROOT
);

// 必须的一行，启用pworks框架，开始处理HTTP请求
require_once('pworks/pworks.php');

// ~~~ end ~~~
}}}

3. pworks框架的设置文件  \pworks.inc.php 的功能如下：
 i. 设置应用名称
 i. 设置框架主要部件的缓存方案
 i. 设置action配置文件

该文件具体内容如下：
{{{#!php
<?php
// ~~~ start ~~~
# ##################################
# 下面的常量必须在应的启动脚本中定义
# 1. APP_ROOT
# 用于指定应用系统的根目录，例如：
# define('APP_ROOT', '/var/www');
#
# 2. PWORK_CONFIG_FILE_PATH
# 用于完全替代当前文件中的设置的文件， 例如：
# define('PWORK_CONFIG_FILE_PATH', APP_ROOT . '/pworks.inc.php');
#
# #################################

define('APP_NAME', 'yun-api');

//For develop mode
define('CONFIG_CACHE_SETTING', 'array');

//For production mode
# define('CONFIG_CACHE_SETTING', 'apc, array');

// 从同目录下的pworks.xml文件中读action的配置
define('PWORKS_XML_CONFIG', APP_ROOT . '/pworks.xml');

// 关闭对配置文件语法的检查功能
define('PWORKS_CONFIG_SYNTAX_CHECK', false);

//For develop mode
define('APP_CACHE_SETTING', 'array');

//For production mode
# define('APP_CACHE_SETTING', 'apc, array');

// ~~~ end ~~~
}}}

4. action的配置文件 \pworks.xml用于设置每个action的与具体实现的映射关系，具体的内容及说明如下：
{{{#!xml
<!-- start -->
<?xml version="1.0" encoding="UTF-8"?>
<!-- top 元素application, 定义了应用的名称， 以及应用默认调用的action -->
<application id=“myapp-api" default-action="restful">
    <!--
    globals 块可以包含0..n 个global元素，每个元素定义一个全局变量的名称和对应的值
    此处定义的全局变量，主要方便在filter，result, 和action中使用和调整
    -->
     <globals>
          <!--
          <global name=“global_var” value=“global_value”>
         -->
     </globals>

<!--
过滤器用于为指定的action统一添加前置处理或者后置处理功能
i. 如果过滤器的type设置为global， 则表示该过滤器应用于全部的action
ii. 在过滤的type设置为global时，可以添加exclude子元素，排除个别的action
iii. 另外，也可以在action的子元素filter中，单独指定action需要使用的过滤器ID
iv. 过滤器可以包含parameter子元素，用于设定一些在过滤器中用到的，需要在部署时更改的配置信息
-->
<filters>
     <filter id="data-filter" class="pworks.mvc.filter.CachedHttpInputFilter" type="global">
          <!--
          <parameter key="messageFilePath" value="conf/common_error_messages.php"/-->
          <parameter key="useMessagePack" value="TRUE"/>
          -->
      </filter>
     <!--
     <filter id="login-filter" class="filter.CheckLoginFilter" type="global">
          <exclude id="restful"/>
          <exclude id="UserLogin"/>
          <exclude id="UpdateProductApi"/>
     </filter>
     -->
</filters>

<!--
结果处理部件的定义
此处只定义了将结果转为json格式的处理器
-->
<resultTypes>
               <resultType id="json" class="pworks.mvc.result.JsonResult" />
          </resultTypes>

<!--
action定义
-->
          <actions>
     <!--
     restful接口是实现restful服务的入口action，此action必须的action
     -->
               <action id="restful" class="pworks.mvc.action.RESTfulEntryAction">
                    <result id="succ" type="json" />
               </action>

               <!--
               Stat接口为此次示例要实现的action, 下面xml定义是按照命名约定书写的简化形式，
               其等价于下面如下的完整定义形式
               <action id=“Stat” class=“action.StatAction”>
                   <result id=“succ”/>
               </action>
               -->               
               <action id=“Stat"/>
          </actions>

</application>
<!-- end -->
}}}

5. 静态URL规则配置文件 /.htaccess, 这里提供的是基于apache的URL rewrite rule， 具体内容如下：
{{{#!sh
# ~~~ start ~~~
Options +FollowSymLinks
RewriteEngine On
RewriteBase /

RewriteRule ^(\w+)\.json$ index\.php\?action=restful&url=$1 [QSA,L]
# ~~~ end ~~~
}}}

6. 服务接口 /action/StatAction.class.php 
{{{#!php
<?php
require_once('pworks/mvc/action/BaseAction.class.php');

class StatAction extends BaseAction{

    public $numbers;

    public function execute(){

        // 检查数列内容，如果：
        // 1. 存在非数值成员，则出警告信息
        // 2. 如果数列中没有任何有效的数值，或者没有给出数列参数，则输出错误信息
        //----------------------------------------------------------------------
        if(is_array($this->numbers)){
            foreach($this->numbers as $index => $number){
                if(!is_numeric($number)){
                    $this->addWarning('numbers['.$index.']', 'number参数的第'. ($index + 1) . '元素是一个无效的数值.');
                    unset($this->numbers[$index]);
                }  
            }
        }

        if(!is_array($this->numbers) || sizeof($this->numbers) == 0 ){
            $this->addError('numbers', '输入参数numbers没有包含有效的数值.');
            // 出现错误，中止后的处理逻辑，直接返回错误信息
            return 'succ';
        }

        $this->setData('max', $this->max());
        $this->setData('min', $this->min());
        $this->setData('avg', $this->avg());
        $this->setData('sum', $this->sum());
        $this->setData('count', $this->count());

        return 'succ';
    }

    private function max(){
        return max($this->numbers);
    }

    private function min(){
        return min($this->numbers);
    }

    private function sum(){
        return array_sum($this->numbers);
    }

    private function count(){
        return sizeof($this->numbers);
    }

    private function avg(){
        return ( $this->sum() / $this->count() );
    }
}
}}}