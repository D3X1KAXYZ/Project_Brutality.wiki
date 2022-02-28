<h1> Frequently Asked Questions </h1>

<h3>Ports</h3>
<details open><summary>Show/Hide</summary>

<h5><u>What port do I use to PB3.0?</u></h5>
<table>
  <thead>
	<th>Source<br>Port</th>
	<th>Minimum<br>Version</th>
	<th>Notes</th>
  </thead>
  <tbody>
	<tr>
		<td><b>GZDooM</b></td>
		<td><b>4.5.0</b></td>
		<td><b>Use the latest version for guaranteed compatibility</b></td>
	</tr>
	<tr>
		<td>LZDooM</td>
		<td>3.88a</td>
		<td>May be discontinued at anytime. Compatibility is not guaranteed.</td>
	</tr>
	<tr>
		<td>Zandronum</td>
		<td><b>Not supported</b></td>
		<td><li>Zandronum does not support ZScript.</li> <blockquote> There are no Official versions of PB3.0 for Zandronum, nor are there plans to make one.<br>Any Zandronum pb3.0 builds are fan made and have no affiliation to the project.<br>We are not responsible for any bugs or the development of said mods</blockquote></td>
	</tr>
  </tbody>
</table>
<dl>
	<dt><h4><u>How do I play on IOS?</u></h4></dt>
	<dd><blockquote> Sadly, there currently is no known PB compatible GZDooM port for IOS</blockquote></dd>
	<dt><h4><u>How do I play on Android?</u></h4></dt>
	<dd><blockquote>You can play using <a title="Buy it here" href="https://play.google.com/store/apps/details?id=com.opentouchgaming.deltatouch&hl=en_US&gl=US">Delta Touch</a>.<Sup><b>Note:</b> We are not sponsored by or affiliated with Delta Touch or Open Touch Gaming.</Sup><br>There are currently no other PB compatible Gzdoom ports for android at the time of of writing this.</blockquote></dd>
	<dt><h4><u>Is it ok if I port it over to Zandronum?</u></h4></dt>
	<dd><blockquote>You are welcome to try, though do be respectful of our work and use proper modding etiquette.</blockquote></dd>
</dl>
</details>

<h3>Loaders and Add-ons <sup>The following section is a wip</sup></h3>
<details open><summary>Show/Hide</summary>
<!--
<table>
	<thead>
		<tr>
			<th></th>
			<th></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td></td>
			<td></td>
		</tr>
	</tbody>
</table>
-->
<!--<h4>loaders</h4>-->
<dl>
	<dt><h4><u>What is a loader?</u></h4></dt>
	<blockquote><dd>A front end mod Loader/launcher is program that makes it easy to configure your source port of choice to run mods and add-ons</dd></blockquote>
	<dt><u>Do I really need this? Drag and drop works just fine for me.</u></dt>
	<blockquote><dd>We highly recommend one, as some mods and add-ons do not load properly. It also makes debugging issues and swapping mods in and out so much easier.</dd></blockquote>
	<dt><H4><u>I am looking for a loader. Any recommendations?</u></H4></dt>
</dl>
<h5>
Developer Recommendations
</h5>
<sup><em><b>The following tables of loaders are based on personal experiences, not cold hard facts. Some info may not be entirely accurate.</b></em></sup>
<table>
	<thead>
		<tr>
			<th>Loader</th>
			<th>Pros</th>
			<th>Cons</th>
			<th>Notes</th>
		</tr>
	</thead>
	<tbody>
		<tr>
		<td><a Href="https://github.com/lcferrum/qzdl/releases"><abbr title="ZDoom launcher">ZDL</abbr></a></td>
		<td><li>A popular launcher</li><li>Simple and Flexible</li></td>
			<td><li>Configs dont always work</li><li>Development is stale</li><li>No built-in library function</li></td>
			<td><li>There are several different stale forks, making finding the latest version confusing</li></td>
		</tr>
		<tr>
		<td><a href="https://github.com/Youda008/DoomRunner/releases">DoomRunner</a></td>
			<td>
				<ul>
					<li>Flexible</li>
					<li>Infinite preset list</li>
					<li>Highly configurable DMFLAGS and multiplayer settings</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>No built-in mod library function</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>Similar feature set and design to zde</li>
					<ul>
						<li>Does not have a built in console output logger</li>
					</ul>
					<li>Development seems to be slow but active</li>
				</ul>
			</td>
		</tr>
		<tr>
		<td><a href="https://github.com/FreaKzero/ssgl-doom-launcher/releases"><abbr title="Super Shotgun Launcher">SSGL</abbr></a></td>
			<td><li>Modern design<li>GUI Themes</li><li>Perfect for beginners</li><li>Good for casual players</li></td>
			<td><li>Development is stale</li><li>Stuck in devpreview state</li><li>Not so great for veterans</li><li>Not as flexible as the above</li></td>
			<td><li>Works best with simple directory layouts</li><li>May be a bit confusing for anyone familiar with other loaders</li><li>Loading directories and files with unrecognized extensions require command-line</li></td>
		</tr>
	</tbody>
</table>
Other launchers
<table>
	<thead>
		<tr>
			<th>Loader</th>
			<th>Pros</th>
			<th>Cons</th>
			<th>Notes</th>
		</tr>
	<tbody>
		<tr>
		<td><a Href="https://www.moddb.com/mods/doom-mod-loader/news/doom-mod-loader-v24-is-out"><abbr title="Doom mod loader">DML</abbr></a></td>
			<td><li>Flexible</li><li>Library allows multiple paths</li><li>Port video and rendering settings</li></td>
			<td><li>UI is window heavy</li><li>Has issues with UI refresh/updates</li></td>
			<td><li>Might be a bit overwhelming at first</li><li>UI text and elements are not uniform</li><li>Loading directories and files with unrecognized extensions require command-line</li></td>
		</tr>
		<tr>
		<td><a Href="https://sourceforge.net/projects/zdexe/files/"><abbr title="ZDoom executor">ZDE</abbr></a></td>
			<td><li>Multiplayer and video configuration settings</li><li>Flexible</li><li>Helpful for debugging</li><li>10 quick profile buttons</li></td>
			<td><li>Development is stale<li>Only 1 pwad directory configurable in library</li></td>
			<td><ul><li>Similar feature set to Doom Runner</li>
			<ul>
				<li>Would only recommend ZDE over Doom Runner if you are a developer</li>
				<li>The ability to pipe zdoom output to ZDE's console is handy for debugging</li>
			</ul>
			<li>Using Ipk3s and other unconventional IWAD files requires deselecting <code>Options->Check for IWAD</code></li>
			</ul>
			</td>
		</tr>
	</tbody>
</table>

<dl>
	<dt><u><h4>My add-ons won't load properly. I keep getting errors.</h4></u></dt>
	<dd><ol>
		<b><li>Make sure your load order is correct</li></b>
		<ol>
			<u><li>Maps</li></u>
			<blockquote><dd>Maps come first in order for Project Brutality or any mods to override the necessary files to make it compatible.</dd></blockquote>
			<u><li>Music Mods</li></u>
			<blockquote><dd>Music mods come after maps so they can override any music that the map may have.</dd></blockquote>
			<u><li>Main Mods</li></u>
			<blockquote><dd>Project Brutality and other mods sit here so they can override the map files but don’t override addon files.</dd></blockquote>
			<u><li>Mod Addons</li></u>
			<blockquote><dd>Supported addons/mods come after your main mod so they don’t get overwritten and cause errors.</dd></blockquote>
			<u><li>HUDs</li></u>
			<blockquote><dd>Heads Up Display addons (HUDs) come last in order to get all the necessary items and mechanics integrated into the HUD.</dd></blockquote>
		</ol>
		<b><li>Check for any updates</li></b>
		<b><li>Check your addons for compatibility issues</li></b>
			<blockquote><ul>
			<li>Add-ons of the same type may cause issues</li>
			<li>Some addons may have their own load order requirements. You should consult any posts or documentation included with add-ons</li>
			<li>Look through the console output for red error messages. Yellow messages can just be ignored as they are warnings, not errors.</li>
			<li>If all else fails, remove/deselect all add-ons and start re-adding the add-ons one by one</li>
			</ul></blockquote>
	</ol></dd>
</dl>

</details>