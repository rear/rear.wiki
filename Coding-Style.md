
# Why

[Relax-and-Recover](https://relax-and-recover.org/) is written in [Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) (Bash version 4 is needed), a language that can be used in various styles. We like to make it easier for everybody to understand the Relax-and-Recover code and subsequently to contribute fixes and enhancements.

Here is a collection of coding recommendations that should help to get a more consistent code base.

Don't be afraid to contribute to Relax-and-Recover even if your contribution does not fully match all this coding recommendations. Currently large parts of the Relax-and-Recover code are not yet in compliance with this coding recommendations. This is an ongoing step by step process. Nevertheless try to understand the idea behind this coding recommendations so that you know how to break them properly (i.e. "learn the rules so you know how to break them properly").

The overall idea behind this coding recommendations is:

# Make yourself understood

<b>Make yourself understood<br>
to make your code maintainable which means<br>
at any time later others still understand your code<br>
so they can properly fix and enhance your code as needed.</b>

From this overall idea the following coding recommendations are derived.

For the fun of it an extreme example what coding style should be avoided:
<pre>
#!/bin/bash
for i in `seq 1 2 $((2*${1-10}-1))`;do echo $((j+=i));done
</pre>
Try to find out what that code is about - it does a useful thing.

# Code must be easy to read

* Variables and functions must have names that explain what they do, even if it makes them longer. Avoid too short names, in particular do not use one-letter-names (like a variable named `i` - just try to 'grep' for it over the whole code to find code that is related to `i`). Use different names for different things so that others can 'grep' over the whole code and get a correct overview what actually belongs to a specific kind of thing. For example `device` is meaningless because there are so many different kind of device-like thingies. From storage devices like disks, partitions, or logical volumes to network interfaces. When those are named `disk`, `partition`, `logical_volume` and `interface` one can distinguish them. In general names should consist of a generic part plus one or more specific parts to make them meaningful. For example `boot_device` is mostly meaningless. Better use names like `boot_partition` versus `efi_system_partition` versus `bios_boot_partition` versus `bootloader_install_device` to make it clear and unambiguous what each thingy actually is about.
* Introduce intermediate variables with meaningful names to tell what is going on.<br>
 For example instead of running commands with obfuscated arguments like<br>
 `rm -f $( ls ... | sed ... | grep ... | awk ... )`<br>
 which looks scaring (what the heck gets deleted here?) better use <pre>
 foo_dirs="..."
 foo_files=$( ls $foo_dirs | sed ... | grep ... )
 obsolete_foo_files=$( echo $foo_files | awk ... )
 rm -f $obsolete_foo_files </pre> that tells the intent behind (regardless whether or not that code is the best way to do it - but now others can easily improve it).
* Use functions to separate longer programs into parts that can be understood independently provided the function can be understood independent of its caller code (i.e. when the function implements some generic functionality) but do not split up longer programs into artificial parts (i.e. keep together what belongs together).
* Avoid `||` and `&&` one-liners.<br>
  Prefer if-then-else-fi blocks.<br>
  Exceptions are simple do-or-die statements like<br>
  `COMMAND || Error "meaningful error message"`<br>
  and only if it aids readability compared to an if-then-fi clause.
* Always use `$( COMMAND )` instead of backticks `` `COMMAND` ``<br>
  because backticks are always hard to read and backticks cannot be nested.
* Use spaces when possible to aid readability like<br>
  `output=( $( COMMAND1 OPTION1 | COMMAND2 OPTION2 ) )`<br>
  instead of  `output=($(COMMAND1 OPTION1|COMMAND2 OPTION2))`<br>
  In particular avoid bash arithmetic evaluation and expansion<br>
  without spaces as in `result=$(((foo-bar)*baz))`<br>
  but prefer readability over compression when possible<br>
  `result=$(( ( foo - bar ) * baz ))`

# Code must be easy to understand (answer the WHY)

Do not only tell **what** the code does and **how** it is implemented (i.e. the implementation details) but also explain what the intent behind is (i.e. the **WHY** behind) to make the code maintainable, in particular to keep the code up to date in the future also by others who did not originally implement it.

* Provide comprehensive comments that tell what the computer should do and also explain **why** it should do it so others understand the intent behind so that they can properly fix issues or adapt and enhance things as needed at any time later. Even if all is totally obvious for you, others who do not know about your particular use case or do not have your particular environment may understand nothing at all about your code - in particular when years later your code has somewhat bitrotted and others intend to update and enhance your code properly.
* When you are uncertain if your code works in all cases (e.g. when you made it based on your particular use case in your particular environment) tell that so that others understand possible limitations (cf. the section "Try hard to care about possible errors").
* When a special way of implementation is used do not only tell what the code does but also explain how it is implemented and **why** it is implemented in this special way (cf. the section "Dirty hacks welcome").
* If there is a GitHub issue or another public accessible URL available for a particular piece of code provide a comment with the GitHub issue or any other URL that tells about the reasoning behind what is done, **why** it is done, how it is implemented, and **why** it is implemented in a particular/special way.

Here the initial example so that one can understand what it is about:
<pre>
#!/bin/bash
# output the first N square numbers
# by summing up the first N odd numbers 1 3 ... 2*N-1
# where each nth partial sum is the nth square number
# see https://en.wikipedia.org/wiki/Square_number#Properties
# because this way is a little bit faster for big N compared to
# calculating each square number on its own via multiplication
N=$1
if ! [[ $N =~ ^[0-9]+$ ]] ; then
    echo "Input must be non-negative integer." 1>&2
    exit 1
fi
square_number=0
for odd_number in $( seq 1 2 $(( 2 * N - 1 )) ) ; do
    (( square_number += odd_number )) && echo $square_number
done
</pre>
Now the intent behind is clear and now others can easily decide if that code is really the best way to do it and easily improve it if needed.

# Try hard to care about possible errors

By default bash proceeds with the next command when something failed. Do not let your code blindly proceed in case of errors because that could make it hard for others to find out that the root cause of a failure is in your code when it errors out somewhere later at an unrelated place with a weird error message which could lead to false fixes that cure only a particular symptom but not the root cause.

* In case of errors better abort than to blindly proceed.
* At least test mandatory conditions before proceeding. If a mandatory condition is not fulfilled abort with `Error "meaningful error message"`, see 'Relax-and-Recover functions' below.

Preferably during development of new scripts or when scripts are much overhauled and while testing new code use `set -ue` to die from unset variables and unhandled errors and use `set -o pipefail` to better notice failures in a pipeline. When leaving the script restore the ReaR default bash flags and options with `apply_bash_flags_and_options_commands "$DEFAULT_BASH_FLAGS_AND_OPTIONS_COMMANDS"` see `usr/sbin/rear` https://raw.githubusercontent.com/rear/rear/master/usr/sbin/rear

Using `set -eu -o pipefail` also in general during runtime on the user's system is currently not recommended because it is a double-edged sword which can cause more problems in practice (i.e. problems for ReaR users) than it intends to solve in theory.

For more details see the ReaR GitHub upstream issue `make rear working with "set -ue -o pipefail"` https://github.com/rear/rear/issues/700 therein in particular https://github.com/rear/rear/issues/700#issuecomment-297954640 and https://github.com/rear/rear/issues/700#issuecomment-297962827 and other comments therein that list examples where `set -e -u -o pipefail` results more problems in practice than it solves.

# Maintain backward compatibility

Implement adaptions and enhancements in a backward compatible way so that your changes do not cause regressions for others.

* One same Relax-and-Recover code must work on various different systems. On older systems as well as on newest systems and on various different Linux distributions.
* Preferably use simple generic functionality that works on any Linux system. Better very simple code than oversophisticated (possibly fragile) constructs.
* When there are incompatible differences on different systems 	distinction of cases with separated code is needed because it is more important that the Relax-and-Recover code works everywhere than having generic code that sometimes fails.

# Dirty hacks welcome

When there are special issues on particular systems it is more important that the Relax-and-Recover code works than having nice looking clean code that sometimes fails. In such special cases any dirty hacks that intend to make it work everywhere are welcome. But for dirty hacks the above listed coding recommendations become mandatory rules:

* Provide a comment in the code that tells what exact code part is a dirty hack (use the term "dirty hack").
* Provide explanatory comments that tell what a dirty hack does together with a GitHub issue or any other public accessible and stable URL that tells about the reasoning behind the dirty hack to enable others to properly adapt or clean up a dirty hack at any time later when the reason for it had changed or gone away.
* Try as good as you can to foresee possible errors or failures of a dirty hack and error out with meaningful error messages if things go wrong to enable others to understand the reason behind a failure.
* Implement the dirty hack in a way so that it does not cause regressions for others.

For example a dirty hack like the following is perfectly acceptable:
<pre>
# FIXME: Dirty hack to make it work
# on "FUBAR Linux version 666"
# where COMMAND sometimes inexplicably fails
# but always works after at most 3 attempts
# see https://github.com/rear/rear/issues/1234567
# Retries have no bad effect on systems
# where the first run of COMMAND works.
COMMAND || COMMAND || COMMAND || Error "COMMAND failed"
</pre>
Another perfectly acceptable dirty hack is to try several commands with same intent like:
<pre>
# FIXME: Dirty hack to make it work
# both on older and newer systems where
# COMMAND1 is provided only on newer systems
# so that COMMAND2 is called as fallback for
# older systems that do not provide COMMAND1
# see https://github.com/rear/rear/issues/1234568
# COMMAND2 has no bad effect on newer systems
# that provide only COMMAND1 but not COMMAND2.
COMMAND1 || COMMAND2 || Error "Neither COMMAND1 nor COMMAND2 worked"
</pre>
# Character encoding

Use only traditional (7-bit) ASCII charactes. In particular do not use UTF-8 encoded multi-byte characters.

* Non-ASCII characters in scripts may cause arbitrary unexpected failures on systems that do not support other locales than POSIX/C. During "rear recover" only the POSIX/C locale works (the ReaR rescue/recovery system has no support for non-ASCII locales) and /usr/sbin/rear sets the C locale so that non-ASCII characters are invalid in scripts. Have in mind that basically all files in ReaR are scripts. E.g. also /usr/share/rear/conf/default.conf and /etc/rear/local.conf are sourced (and executed) as scripts.
* English documentation texts do not need non-ASCII characters. Using non-ASCII characters in documentation texts makes it needlessly hard to display the documentation correctly for any user on any system. When non-ASCII characters are used but the user does not have the exact right matching locale set on his system arbitrary nonsense can happen, cf.
https://en.opensuse.org/SDB:Plain_Text_versus_Locale
* The plain UTF-8 character encoding is compatible with ASCII but
setting LANG to en_US.UTF-8 is not ASCII compatible, see this mail
https://lists.opensuse.org/opensuse-packaging/2017-11/msg00006.html
that reads (excerpt):
<pre>
Setting LANG to en_US.UTF-8 is a horrible idea for scripts
...
collating order and ctypes get in the way
as it's not ASCII compatible
</pre>

# Text layout

* Indentations only with space characters, never with tabs.
* The usual indentation is 4 spaces.
* Block level statements like `if CONDITION ; then` should be in one same line<br>
  Example:
<pre>
while CONDITION1 ; do
    COMMAND1
    if CONDITION2 ; then
        COMMAND2
    else
        COMMAND3
    fi
    COMMAND4
done
</pre>

# Variables

* Curly braces only where really needed:<br>
  `$FOO` instead of `${FOO}`, but for example `${FOO:-default_value}`<br>
  except `${FOO}` aids readability compared to `$FOO` for example as in<br>
  `PREFIX${FOO}.SUFFIX` versus `PREFIX$FOO.SUFFIX` that is harder to read.
 * All variables that are used in more than a single script must be all-caps:<br>
  `$FOO` instead of `$foo` or `$Foo`. 
* Append to string via `STRING+=" appended words"`<br>
  but prepend via `STRING="prepended words $STRING"`
* Append to array via `ARRAY+=( appended elements )`<br>
  but prepend via `ARRAY=( prepended elements "${ARRAY[@]}" )`
* Variables that are used only locally should be lowercased and must be marked with `local` like:
<pre>
local foo="default_value"
local bar baz
bar="$( COMMAND1 )"
baz="$( COMMAND2 )" || Error "COMMAND2 failed"
</pre>
Avoid `local bar="$( COMMAND1 )"` because `set -e` will not exit if COMMAND1 exits with a non-zero status.<br>
Also `local baz="$( COMMAND2 )" || Error "COMMAND2 failed"` will not error out if COMMAND2 failed.<br>
See https://github.com/koalaman/shellcheck/wiki/SC2155

All scripts in usr/share/rear/ are sourced from within the Source() function so you can and should use `local` for local variables in scripts.

# Functions

* Use the `function` keyword to define a function.
* Function names should be lower case, words separated by underline (`_`).
* In general local variables in functions must be marked with `local` to avoid that a variable with same name that may exist outside of the function (e.g. a variable in a script) could get set to an unintended new value by the function.
* Local helper functions must be 'unset' because bash does not support 'local function ...' to ensure that only locally intended specific helper functions cannot be misused as generic global functions (cf. https://unix.stackexchange.com/questions/104755/how-can-i-create-a-local-function-in-my-bashrc and https://github.com/rear/rear/pull/3647#issuecomment-5951434875)

Example of a helper function that is meant to be used only within one specific script:
<pre>
# 123_do_something.sh
local ...
...
function help_to_do_something () {
    local ...
    ...
}
...
if ! help_to_do_something ; then
    LogPrintError "aborting do_something (help_to_do_something failed)"
    unset -f help_to_do_something
    return 1
fi
...
unset -f help_to_do_something
</pre>

Example of a generic global function with nested helper functions:
<pre>
function install_bootloader () {
    local bootloader_install_device="$1"
    if ! test "$bootloader_install_device" ; then
        BugError "install_bootloader() called without bootloader_install_device argument"
    fi
    if ! test -b "$bootloader_install_device" ; then
        Error "Cannot install bootloader on '$bootloader_install_device' (no block device)"
    fi
    Debug "Installing bootloader on '$bootloader_install_device'"
    function bios_bootloader_install () {
        local ...
        Debug "Installing bootloader for BIOS booting"
        ...
    }
    function efi_bootloader_install ()  {
        local ...
        Debug "Installing bootloader for EFI booting"
        ...
    }
    ...
    unset -f bios_bootloader_install efi_bootloader_install
}
</pre>

# Relax-and-Recover functions

Use the available Relax-and-Recover functions when possible instead of re-implementing basic functionality again and again. The Relax-and-Recover functions are implemented in various [lib/*-functions.sh files]( https://github.com/rear/rear/tree/master/usr/share/rear/lib).

* `is_true` and `is_false`:<br>
 See [lib/global-functions.sh](https://raw.githubusercontent.com/rear/rear/master/usr/share/rear/lib/global-functions.sh) how to use them.<br>
 For example instead of using<br>
 `if [[ ! "$FOO" =~ ^[yY1] ]] ; then`<br>
 use<br>
 `if ! is_true "$FOO" ; then`<br>
 Note that `! is_true` is not the same as `is_false`. Read the documentation how to use those functions.
* `mathlib_calculate`:<br>
 For mathematical calculations use mathlib_calculate() unless strict integer calculation is required, see [lib/global-functions.sh](https://github.com/rear/rear/blob/master/usr/share/rear/lib/global-functions.sh#L399) how to use it.<br>
 For example instead of using bash arithmetic<br>
 `result=$(( 2**32 * 2**32 ))`<br>
 that fails because numbers get too big for bash use<br>
 `result=$( mathlib_calculate "2^32 * 2^32" )`

# test, [, [[, ((

* Use `[[` where it is required (e.g. for pattern matching or complex conditionals) and `[` or `test` everywhere else.
* `((` is the preferred way for numeric comparison, variables don't need to be prefixed with `$` there.

# Paired parentheses

Use paired parentheses for `case` patterns so that editor commands (like '%' in 'vi') that check for matching opening and closing parentheses work everywhere in the code.

Example:
<pre>
case WORD in
    (PATTERN1)
        COMMAND1
        ;;
    (PATTERN2)
        COMMAND2
        ;;
    (*)
        COMMAND3
        ;;
esac
</pre>

# Beware of the emptiness

There is a global `shopt -s nullglob extglob` setting in usr/sbin/rear where the `nullglob` setting means that bash pathname expansion patterns get removed (i.e. they become the empty string) when there is no file or directory that matches. For example when `foo*bar` is used but no file matches, then `foo*bar` is removed.

Assume `foo*bar` is used but no file matches, then

* `ls foo*bar` becomes plain `ls` which lists all files in the current working directory instead of the intended files
* `grep SOMETHING foo*bar` becomes `grep SOMETHING` which searches for SOMETHING in the standard input (i.e. on stdin) that is normally what the user types in on his keyboard instead of the intended search for SOMETHING in files that match `foo*bar` but usually while ReaR is running the user does not type on his keyboard so `grep SOMETHING` waits endlessly for input and for the user it looks as if ReaR has hung up

Be prepared for possibly empty or empty looking (i.e. blank) values:

For example code like
<pre>
for file in "${FILES[@]}" ; do
    if grep -q SOMETHING $file ; then
        ...
    fi
done
</pre>
hangs up in `grep SOMETHING` (cf. above) if the FILES array contains an empty or blank element so in this case proper quoting results fail-safe code
<pre>
for file in "${FILES[@]}" ; do
    if grep -q SOMETHING "$file" ; then
        ...
    fi
done
</pre>
while in other cases one must explicitly test the value like
<pre>
for user in "${USERS[@]}" ; do
    # Ensure $user is a single non empty and non blank word
    # (no quoting because test " " returns zero exit code):
    test $user || continue
    echo $user >>valid_users
done
</pre>
when empty or blank lines are wrong in the valid_users file.

Be prepared for possibly empty command options:

In particular in non-debug modes the ReaR variables `v` and `verbose` are empty
so those variables must be used without quoting to avoid that they falsely become
an unwated additional empty argument for example as in
<pre>
unset v
touch myfile
set -x
cp "$v" myfile myfile.old

+ cp '' myfile myfile.old
cp: target 'myfile.old' is not a directory
</pre>
cf. https://github.com/rear/rear/pull/3571#issuecomment-3938572559

# Return early, return often

The scripts in usr/share/rear/ are read and executed by the bash 'source' builtin command from within ReaR's Source() function so you can 'return' early if the actual work of a script is not needed and you may also 'return' as soon as all needed work is done.

Example:
<pre>
local this_script_name
this_script_name="$( basename ${BASH_SOURCE[0]} )"
# Check if this script needs to be run:
if ! CONDITION1 ; then
    Log "Skipping '$this_script_name' - not needed because ..."
    return
fi
# Do the actual work:
if CONDITION2 ; then
    # Do all what needs to be done in case of CONDITION2:
    ...
    return
fi
# Do all what needs to be done in the default case:
...
</pre>
Usually this way it is easier to understand what the script actually does compared to nested conditions like
<pre>
local this_script_name
this_script_name="$( basename ${BASH_SOURCE[0]} )"
# Check if this script needs to be run:
if CONDITION1 ; then
    # Do the actual work:
    if CONDITION2 ; then
        # Do all what needs to be done in case of CONDITION2:
        ...
    else
        # Do all what needs to be done in the default case:
        ...
    fi
else
    Log "Skipping '$this_script_name' - not needed because ..."
fi
</pre>
Same with checking for mandatory conditions:<br>
Better error out early
<pre>
MANDATORY_CONDITION || Error "MANDATORY_CONDITION not fulfilled"
# Do the actual work:
...
</pre>
than nested code for the actual work
<pre>
if MANDATORY_CONDITION ; then
    # Do the actual work:
    ...
else
    Error "MANDATORY_CONDITION not fulfilled"
fi
</pre>

# What to do with stdin, stdout, and stderr

When usr/sbin/rear is running in debug modes (with '-d' or '-D')
both stdout and stderr are redirected into ReaR's log file,
see https://github.com/rear/rear/issues/885
and https://github.com/rear/rear/issues/2416

In non-debug modes (in particular also in verbose mode with '-v')
stdout and stderr are discarded unless ReaR aborts via its Error function.
In non-debug modes stdout and stderr are redirected to a temporary file
to make stdout and stderr (in particular of failed programs) available
for the Error function to extract some latest messages and show them in ReaR's log file,
cf. https://github.com/rear/rear/pull/2633

The original stdin, stdout, and stderr file descriptors when usr/sbin/rear was launched are saved as fd6, fd7, and fd8 respectively, cf. https://github.com/rear/rear/pull/1391#issuecomment-311040948

To let messages appear on the user's terminal and to get user input from the user's keyboard wherefrom usr/sbin/rear was launched either use fd6 (for stdin) and fd7 or fd8 (for stdout or stderr) directly or better use ReaR's intended functions for user input and user output in usr/share/rear/lib/_input-output-functions.sh like LogPrint, LogPrintError, LogUserOutput, and UserInput.

The output on the user's terminal is neither meant for logging nor for debugging. Unless usr/sbin/rear was launched with '-v' or '-d' or '-D' there should be no messages on the user's terminal (user input dialogs via UserInput appear on the user's termial in any case). When usr/sbin/rear was launched with '-v' or '-d' or '-D' the output on the user's terminal is only meant as generic high-level information what is going on while usr/sbin/rear is running. To display such information use `LogPrint "meaningful message"` which also logs the message in ReaR's log file (to error out use `Error "meaningful error message"`).

All what could be useful for later debugging in case of issues must appear in ReaR's log file. Usually command output should not appear on the user's terminal but in ReaR's log file. Because stdout and stderr are redirected into ReaR's log file in debug modes (and discarded otherwise) you should omit things like '1>/dev/null' or '2>/dev/null' or '&>/dev/null' to have all messages in the log file where they help to identify the root cause of a problem when debugging. On the other hand if a program is needlessly verbose you may use '1>/dev/null' or '2>/dev/null' or '&>/dev/null' as appropriate to avoid that the log file is "polluted" with useless messages, in particular to suppress needlessly scaring "WARNING" messages of oververbose or overcautious programs that may cause more confusion than help while searching for the root cause of a problem, cf. the "WARNING is a waste of my time" blog https://blog.schlomo.schapiro.org/2015/04/warning-is-waste-of-my-time.html for example see the comment with that URL in https://github.com/rear/rear/blob/master/usr/share/rear/build/GNU/Linux/400_copy_modules.sh

Careful with tools that may (sometimes) prompt for user input!

Some tools prompt for user input like an explicit user confirmation response ('yes' or 'y') under this or that special circumstances. When stdout output is discarded or redirected into ReaR's log file those tool's prompt becomes invisible for the user and the tool waits endlessly for user input. Usually one can specify a 'force' or a 'script' option or a 'non-interactive' mode or an automated 'yes' response mode so that the tool does not prompt for user input. Otherwise one must call the tool with the original stdin, stdout, and stderr file descriptors when usr/sbin/rear was launched fd6, fd7, and fd8 as needed like
<pre>
COMMAND ... 0&lt;&amp;6 1&gt;&amp;7 2&gt;&amp;8
</pre>
This way no COMMAND output is in ReaR's log file but it is more important that things work well for the user than having everything in the log and it is still possible to have something meaningful in the log like
<pre>
if COMMAND ... 0&lt;&amp;6 1&gt;&amp;7 2&gt;&amp;8 ; then
    Log "COMMAND finished with zero exit code"
else
    LogPrintError "COMMAND failed with non-zero exit code $?"
    LogPrint "Trying FALLBACK_COMMAND instead"
    if FALLBACK_COMMAND ... 0&lt;&amp;6 1&gt;&amp;7 2&gt;&amp;8 ; then
        Log "FALLBACK_COMMAND finished with zero exit code"
    else
        Error "FALLBACK_COMMAND failed with non-zero exit code $?"
    fi
fi
</pre>
# It should be possible to run ReaR unattended

For user dialogs that are implemented in ReaR via the UserInput function the user can predefine automated input values, see the USER_INPUT variables description in [usr/share/rear/conf/default.conf](https://raw.githubusercontent.com/rear/rear/master/usr/share/rear/conf/default.conf)

For tools that prompt for an explicit user confirmation response ('yes' or 'y') under this or that special circumstances it should be possible to run ReaR with redirected stdin for example to the output of /usr/bin/yes like
<pre>
exec 0&lt; &lt;( yes )
</pre>
or even with input speed throttling and 'y'/'yes' toggling like
<pre>
exec 0&lt; &lt;( while true ; do echo 'y' ; sleep 1 ; echo 'yes' ; sleep 1 ; done )
</pre>

Accordingly tools that must run interactively (like an interactive backup restore program that cannot run automated) must be called with the original stdin, stdout, and stderr file descriptors when usr/sbin/rear was launched
<pre>
COMMAND ... 0&lt;&amp;6 1&gt;&amp;7 2&gt;&amp;8
</pre>

# See also

[Relax-and-Recover Development](http://relax-and-recover.org/development/)

[How to contribute to Relax-and-Recover](https://en.opensuse.org/SDB:Disaster_Recovery#How_to_contribute_to_Relax-and-Recover_.28rear.29)

[Google Shell Style Guide](https://google.github.io/styleguide/shell.xml)

[Filenames and Pathnames in Shell: How to do it Correctly](http://www.dwheeler.com/essays/filenames-in-shell.html)

[Bash scripting quirks & safety tips](http://jvns.ca/blog/2017/03/26/bash-quirks/?utm_source=cronweekly.com)

[pure bash bible](https://github.com/dylanaraps/pure-bash-bible)