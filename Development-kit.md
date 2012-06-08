<div class="page" id="wiki-wrapper">
<div id="head">
  <h1 class="instapaper_title">Development Kit</h1>
  <ul class="wiki-actions readability-extra">
    <li class="gollum-minibutton"><a class="minibutton bigger action-page-history" href="/oneclick/rubyinstaller/wiki/Development-Kit/_history">
       <span>Page History</span>
     </a></li>
  </ul>
</div>
<div id="wiki-content">
  <div class="wrap">
  <div class="gollum-textile-content instapaper_body" id="wiki-body">
    <div class="markdown-body">
      <h3>DevKit Overview</h3>
<p>The DevKit is a toolkit that makes it easy to build and use native C/C++ extensions such as RDiscount and RedCloth for Ruby on Windows.</p>
<p>Simply download, double-click, choose an installation directory, run the Ruby install helper script, possibly tweak a <code>config.yml</code> file for your system specifics, and you’re ready to start using native Ruby extensions.</p>
<p>Questions from the end user: I downloaded DevKit as exe file, unpacked it. Should I place it to some permanent location and then run installation scripts or I can simply run installation script and then delete the unpacked DevKit folder (in a second case I assume that this script injects DevKit into Ruby installation in some way)? &ndash; the answer to this question should be placed in first lines of installation guide as it is very important.</p>
<h3>DevKit Background</h3>
<p>One of the challenges many Ruby on Windows users have is how to easily use native RubyGems from the community such as the <a href="http://rubygems.org/gems/rdiscount/">rdiscount</a> or <a href="http://rubygems.org/gems/curb/">curb</a> gems. In many cases this isn’t a problem because the extension author has provided a binary gem compatible with the users Ruby environment. In other cases, only the extension source code is available in the gem and the user is expected to have a “sane” environment installed and configured in order to build and use the native gem. A “sane” environment typically means a system with <code>make, gcc, sh</code> and similar *nix build tools installed.</p>
<p>This expectation of a “sane” build environment is not always true for Windows users and is the primary reason why the DevKit was created. The DevKit, based upon <span class="caps">MSYS</span> and MinGW components, is an easy-to-install and easy-to-use solution for quickly setting up a “sane” build environment, enabling you to use most native RubyGems developed by the Ruby community.</p>
<p>We use the DevKit internally for the RubyInstaller project.  The DevKit is used to build <span class="caps">MRI</span> Ruby and the required dependencies needed to deliver the RubyInstaller for Windows.  Many community members also use the DevKit as their “foundation” toolkit for building other native software.</p>
<p>The DevKit is currently available for download as a self-extracting archive and a Windows installer is in development.</p>
<h3>Requirements</h3>
<ul>
<li>Window XP or greater (32 or 64-bit).</li>
	<li>A Ruby installation from RubyInstaller. This is important as it will not work with any other version of Ruby (e.g. old One-Click)</li>
	<li>
<em><strong><span class="caps">NOTE</span>:</strong></em> for the legacy RubyInstaller v1.8.6 use the <code>DevKit-3.4.5</code> available at our <a href="http://rubyinstaller.org/downloads/archives">archive downloads</a> page. For RubyInstaller versions 1.8.7, 1.9.2, and 1.9.3 use the <code>DevKit 4.5.2</code> from our main <a href="http://rubyinstaller.org/downloads/">downloads</a> page.</li>
</ul><h3>Installation Instructions</h3>
<p>While installation is (in general) simple, please ensure you carefully follow each step below.</p>
<h4>1. Preparation</h4>
<ul>
<li>If you previously installed the legacy DevKit <code>devkit-3.4.5r3-20091110.7z</code>, its artifacts were extracted into each Ruby installation and need to be manually removed. Remove the <code>gcc.bat, make.bat, and sh.bat</code> stub batch files in <code>&lt;RUBY_INSTALL_DIR&gt;\bin</code> and the <code>&lt;RUBY_INSTALL_DIR&gt;\devkit</code> subdirectory for each Ruby installation using the legacy DevKit.</li>
	<li>If you previously installed one of the legacy self-extracting DevKit’s, follow the <a href="http://github.com/oneclick/rubyinstaller/wiki/FAQ#upgrade_dk"><span class="caps">SFX</span> DevKit upgrade</a> instructions.</li>
</ul><h4>2. Download Files</h4>
<ul>
<li>The current DevKit is available at the <a href="http://rubyinstaller.org/downloads/">RubyInstaller download</a> page with older versions available at the <a href="http://rubyinstaller.org/downloads/archives/">archives</a> page. As backup, check our <a href="http://github.com/oneclick/rubyinstaller/downloads/">GitHub downloads</a> page.</li>
</ul><h4>3. Extract Files</h4>
<ul>
<li>Left double-click the self-extracting executable (<span class="caps">SFX</span>) downloaded from Step 2 and choose a directory (without spaces) to install the DevKit artifacts into. For example, <code>C:\DevKit</code>. <strong><span class="caps">NOTE</span>:</strong> the <span class="caps">SFX</span> is really a 7-Zip archive with a bit of embedded magic. If you already have <a href="http://7-zip.org/">7-Zip</a> installed, you can simply right-click it and extract its contents as you would a normal 7z archive. In the instructions that follow, the directory that you selected is identified as <code>&lt;DEVKIT_INSTALL_DIR&gt;</code>.</li>
</ul><h4>4. Run Installation Scripts</h4>
<ul>
<li>
<code>cd &lt;DEVKIT_INSTALL_DIR&gt;</code> from Step 3 above.</li>
	<li>
<code>ruby dk.rb init</code> to generate the <code>config.yml</code> file to be used later in this Step. Your installed Rubies will be listed there (only those installed by a RubyInstaller package are detected at present).</li>
	<li>edit the generated <code>config.yml</code> file to include installed Rubies not automagically discovered or remove Rubies you do not want to use the DevKit with.</li>
	<li>
<em><strong>[optional]</strong></em> <code>ruby dk.rb review</code> to review the list of Rubies to be enhanced to use the DevKit and verify the changes you made to it are correct.</li>
	<li>finally, <code>ruby dk.rb install</code> to DevKit enhance your installed Rubies. This step installs (or updates) an <code>operating_system.rb</code> file into the relevant directory needed to implement a RubyGems <code>pre_install</code> hook and a <code>devkit.rb</code> helper library file into <code>&lt;RUBY_INSTALL_DIR&gt;\lib\ruby\site_ruby</code>. <strong><span class="caps">NOTE</span>:</strong> you may need to use the <code>--force</code> option to update (with backup of the originals) the above mentioned files as discussed at the <a href="https://github.com/oneclick/rubyinstaller/wiki/FAQ#upgrade_dk"><span class="caps">SFX</span> DevKit upgrade</a> <span class="caps">FAQ</span> entry.</li>
</ul><h4>5. Test Installation</h4>
<ul>
<li>Confirm your Ruby environment is correctly using the DevKit by running <code>gem install rdiscount --platform=ruby</code>.  RDiscount should install correctly and you should see <code>Temporarily enhancing PATH to include DevKit...</code> in the screen messages.  Next run <code>ruby -rubygems -e "require 'rdiscount'; puts RDiscount.new('**Hello RubyInstaller**').to_html"</code> to confirm that the rdiscount gem is working.</li>
</ul><h4>Troubleshooting</h4>
<p>Please refer to <a href="/oneclick/rubyinstaller/wiki/Troubleshooting" class="internal present">Troubleshooting</a> for known issues or <a href="http://groups.google.com/group/rubyinstaller">RubyInstaller Google Group</a> for further help.</p>
<h3>Example Native RubyGem Installations using the DevKit</h3>
<p>Once you’ve installed the DevKit you’ll discover there are but a few different types of native installation scenarios to deal with.</p>
<ul>
<li>The Typical Install Scenario &ndash; most of the native RubyGems you’re likely to encounter can be installed by running something similar to <code>gem install bson_ext --platform=ruby</code>. It’s crucial that you include the <code>--platform=ruby</code> option to force RubyGems to build the native gem rather than potentially installing an incorrect binary gem.</li>
</ul><ul>
<li>The Manual Install Scenario &ndash; sometimes a native RubyGem requires additional artifacts to already exist on your system and be usable.  One such gem is <a href="http://rubygems.org/gems/curb/">curb</a> which requires <a href="http://curl.haxx.se/">curl’s</a> native header and library files in order be built and installed.  In this scenario you need to tell RubyGems where to find those headers and library files by using a command similar to <code>gem install curb --platform=ruby -- --with-curl-lib="C:/curl/bin" --with-curl-include="C:/curl/include"</code>. In addition, the curl library found in the directory specified with <code>--with-curl-lib</code> must be on your <code>PATH</code> for use at runtime by the curb gem.</li>
</ul><ul>
<li>The Hacky Developer Scenario &ndash; a developer building native gems wants to be able to quickly test that their <code>extconf.rb</code> file used to create a <code>Makefile</code> for the native library works correctly. To shorten the development cycle, the DevKit enables the developer to run <code>ruby -rdevkit extconf.rb</code>.</li>
</ul><h3>Accessing the Full MSys/MinGW Environment</h3>
<p>To access all of the <span class="caps">MSYS</span>/MinGW tools from a Command Prompt shell, run the <code>devkitvars.bat</code> helper script (lives in <code>&lt;DEVKIT_INSTALL_DIR&gt;</code>) to update the shell’s <code>PATH</code> environment variable. Similarly, if you’re using PowerShell, run the <code>devkitvars.ps1</code> helper script.</p>
<p>Alternatively, you can load the DevKit Environment programmatically using <code>require "devkit"</code>.</p>
<h3>Building the DevKit</h3>
<p>As the DevKit is a fundamental part of the RubyInstaller build recipes, you can always build your own DevKit by simply:</p>
<ol>
<li><code>git clone git://github.com/oneclick/rubyinstaller.git</code></li>
	<li><code>cd rubyinstaller</code></li>
	<li><code>rake devkit sfx=1</code></li>
</ol><h3>Next Steps</h3>
<p>Now that you’ve installed the DevKit, you should be able to use many of the native C RubyGems without problems.</p>
<p>However, some extensions may require additional header and library files to also be installed, and still other extensions may need additional work done by the authors in order to get them to compile with the MSys/MinGW based DevKit. If you have problems, please drop us a line at our <a href="http://groups.google.com/group/rubyinstaller">RubyInstaller Google Group</a></p>
    </div>
  </div>
  </div>

</div>
<div id="gollum-footer">
  <p id="last-edit">
    Last edited by minitech, <time title="2012-04-26 16:50:45" datetime="2012-04-26T16:50:45-07:00" class="js-relative-date">April 26, 2012</time>
  </p>
</div>
</div>