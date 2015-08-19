Java Code format is a slightly modified version of google code style:  http://google.github.io/styleguide/javaguide.html

- Use Unix style line endings, remove DOS line endings (^M) when you come across them.


Code formatter and cleanup template (can be imported into eclipse and intelliJ) is checked in: 
- https://github.com/triplea-game/triplea/blob/master/triplea_java_eclipse_format_style.xml
- https://github.com/triplea-game/triplea/blob/master/triplea_java_eclipse_cleanup.xml


### Format Discussions
- https://github.com/triplea-game/triplea/issues/18
- https://github.com/triplea-game/triplea/issues/19

### Current Deviations from google formatter
- setting id="org.eclipse.jdt.core.formatter.comment.line_length" value="120"
- setting id="org.eclipse.jdt.core.formatter.join_lines_in_comments" value="false"
- setting id="org.eclipse.jdt.core.formatter.join_wrapped_lines" value="false"
- setting id="org.eclipse.jdt.core.formatter.lineSplit" value="120"
- setting id="org.eclipse.jdt.core.formatter.put_empty_statement_on_new_line" value="true"


### Installing the formatter in IntelliJ
1. Import the xml into intellij's java code style, and then choose it as your style
2. Edit the general and java code style to use 2 spaces for tab size and indent, and 4 for continuation indent.
3. On java code style imports tab, change class and name counts to 99, and then delete the two lines under "packages to use import with *"
4. Download the plugin "Eclipse Code Formatter" and restart intellij
5. Open up settings again and go to 'other settings' and enable the plugin. Make sure the following are checked: "Use the Eclipse code formatter", "Enable Java", "Use Eclipse 4.4 Java formatter / otherwise Eclipse 4.5 ....", "Optimize Imports"
6. Browse and select the Eclipse java formatter config file.

### Installing the formatter in eclipse
Project preferences > Java > java format, import and select the eclipse format xml file.
- TODO: these instructions are rough and from memory, remove this todo if these steps are accurate. 
