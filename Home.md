Welcome to the zentaopms wiki!
https://www.zentao.pm/book/zentaomanual/free-open-source-alm-tool-source-code-15.html

<div class="article book-content" id="book" data-id="15"> 
        <header> 
          <h2>
            Source Code Installation (for all systems)
          </h2> 
          <dl class="dl-inline"> 
            <dd data-toggle="tooltip" data-placement="top" data-original-title="Added on 
              <strong>2015-09-09 16:14:35</strong> ">
              <i class="icon-time icon-large"></i> 2015-09-09 16:14:35
            </dd> 
            <dd data-toggle="tooltip" data-placement="top" data-original-title="Author 
              <strong>azalea</strong> ">
              <i class="icon-user icon-large"></i> azalea
            </dd> 
            <dd data-toggle="tooltip" data-placement="top" data-original-title="Read 
              <strong>13154</strong> ">
              <i class="icon-eye-open"></i> 13154
            </dd> 
            <dd data-toggle="tooltip" data-placement="top" data-original-title="" title="">
              <i class="icon-edit icon-large"></i>Last edited by Taotao on 2021-06-17 14:51:35 
            </dd> 
          </dl> 
          <section class="abstract">
            <strong>Summary</strong> : Except for the one-click installation packages, you can also install the ZenTao runtime using source code package.
          </section> 
        </header> 
        <section class="article-content"> 
          <ul class="nav nav-content">
            <li>
            <a href="#0">1. Deploy PHP and MySQL runtime environment</a></li>
            <li>
            <a href="#1">2. Download ZenTao source code</a></li>
            <li>
            <a href="#2">3. Installation Steps</a></li>
            <li>
            <a href="#3">4.Reuse your Apache and MySQL&nbsp;(Optional)</a></li>
          </ul>
          <div class="content">
            <p>
              Except for the one-click installation packages, you can also install the&nbsp;ZenTao runtime&nbsp;using source code package.
            </p>
            <h4 id="0">
              <strong>1. Deploy PHP and MySQL runtime environment</strong>
            </h4>
            There are many installation guides for PHP and MySQL, but you should pay attention to the followings.<br>
            1.1 ZenTao requires modules like 
            <strong>pdo</strong>, 
            <strong>pdo_mysql</strong>, 
            <strong>json</strong>, and 
            <strong>filter</strong>, so make sure that PHP environment can load these modules.<br> 
            1.2 
            <strong>
            <strong>Linux + Apache + PHP(5.3/5.4/5.5/5.6/7.0/7.1 + MySQL(5.5/5.6)/mariadb</strong></strong> is recommended, followed by Nginx, while IIS+PHP is not recommended.<br> 
            <p>
              1.3 On Linux,&nbsp; it is NOT recommended to compile and install&nbsp;PHP. You'd better install the PHP by built-in Package Manager.
            </p>
            <h4 id="1">
              2. Download ZenTao source code
            </h4>
            2.1 Download the latest source code (.zip file) from the 
            <a href="/">ZenTao official website</a>.<br> 
            <p>
              2.2 Unzip to get 'zentaoalm' directory. Copy it to the doc directory of webserver, such as 'www' or 'htdocs' of Apache.
            </p>
            <p>
              <span style="line-height:1.57142857;">2.3&nbsp;Visit http://
              <em>IP:PORT</em>/zentaoalm/www/index.php and it will automatically start the installation.</span>
            </p>
            <h4 id="2">
              3. Installation Steps
            </h4>
            <p>
              &nbsp;3.1 Welcome splash
            </p>
            <p>
              <img src="https://cdn.zsite.net/us1/upload/202106/f_f7ffcc7f74189d46535de248e8389d7b.png" alt="">
            </p>
            <p>
              <br>
            </p>
            <p>
              &nbsp;3.2 System checkup
            </p>
            <p>
              <img src="https://cdn.zsite.net/us1/upload/202003/f_68f235a46c5cf0abb25387ae275491fc.png" alt="">
            </p>
            <p>
              <br>
            </p>
            <p>
              &nbsp;3.3 Database configuration
            </p>
            <p>
              <img src="https://cdn.zsite.net/us1/upload/202003/f_1a3fd5fa1ea246111bafb33fe33869f5.png" alt="">
            </p>
            <p>
              <br>
            </p>
            <p>
              &nbsp;3.4 Admin account
            </p>
            <p>
              <img src="https://cdn.zsite.net/us1/upload/202003/f_cd30c7879d0e6af205678f6701e4a695.png" alt="">
            </p>
            <p>
              <br>
            </p>
            <p>
              &nbsp;3.5 Finish Installation
            </p>
            <p>
              <img src="https://cdn.zsite.net/us1/upload/202003/f_d2729a1cf14724c0b22fe36d98f67720.png" alt="">
            </p>
            <h4 id="3">
              4.Reuse your Apache and MySQL&nbsp;(Optional)
            </h4>
            <p>
              Try 
              <a href="http://www.zdoo.org/">
              <u>Zdoo</u></a>&nbsp;(our team&nbsp;collaborative product)),&nbsp;
              <a href="http://www.zsite.net/">
              <u>Zsite</u></a>&nbsp;(our CMS product)&nbsp; and 
              <a href="https://github.com/easysoft/xuanxuan">
              <strong>
              <u>Xuanxuan</u></strong></a>(our IM for self hosted)&nbsp;
            </p>
          </div> 
        </section> 
        <section>
          <ul class="files-list clearfix">
          </ul>
        </section> 
        <footer> 
          <p class="small">
            <strong class="text-muted">Tags</strong>
            <span class="article-keywords"> : project management tool source code, open source project management system, bug tracking system, scrum tools, agile tools</span>
          </p> 
          <ul class="pager pager-justify"> 
            <li class="previous" title="Lampp Installation in Linux">
            <a href="/book/zentaomanual/free-open-source-project-management-software-in-lampp-165.html" style="max-width: 386.55px;">
            <i class="icon-arrow-left"></i> 
            <span>Lampp Installation in Linux</span></a></li> 
            <li class="back"> 
            <a href="/book/zentaomanual.html">
            <i class="icon-list-ul"></i> Back to Contents</a> </li> 
            <li class="next" title="Source Code Installation for macOS">
            <a href="/book/zentaomanual/zentao-for-macos-installation-243.html" style="max-width: 386.55px;">
            <span>Source Code Installation for macOS</span> 
            <i class="icon-arrow-right"></i></a></li> 
          </ul> 
        </footer> 
      </div>