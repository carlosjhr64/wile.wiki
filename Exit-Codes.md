# Exit codes 0 to 255: every definition found, by source

An exhaustive listing of process exit codes, compiled from the definition sets
surveyed in the Wile exit-code review (October 2026). It began as a listing of
BSD `sysexits.h` alone - the definitions `help_parser` uses, and that Wile keeps -
and was expanded with the additional semantics that review turned up: the C
library, the de facto Unix 0/1/2 convention, Bash and POSIX shell reservations,
signal reporting, the LSB init-script and service-status codes, systemd, several
Unix tools, and the Ruby ecosystem (Ruby itself, help_parser, Wile, Bundler, Thor,
RuboCop, Reek, Cucumber).

For the proposed definitions Wile itself would adopt from this survey, see
[[Wile Sysexits|Wile-Sysexits]].

How to read the table:

- One row per definition. When sources define the same code differently, the
  code gets an additional row for each conflicting definition - conflicts are
  shown, not resolved.
- A code with a single blank row is defined by none of the sources surveyed.
- The only universal definition is 0: success. Everything else is convention,
  and the conventions disagree - most notoriously, Reek and RuboCop assign 1
  and 2 opposite meanings.

Patterns and ranges that are not per-code definitions:

- Shells report a process killed by signal n as 128 + n, covering 129-192; the
  commonly seen cases are itemized in the table (130, 137, 139, 141, 143). A
  signal death is not an exit code the process chose.
- LSB reserves whole ranges for init scripts: 8-99 for future LSB use, 100-149
  for distribution use, 150-199 for application use, 200-254 reserved. systemd
  uses codes from 200 up for its own service-startup failures (itemized).
- GNU guidance is to reserve numbers above 128 for special purposes, and never
  to use a count of failures as an exit code (a count can reach 256 and wrap
  to 0, a false success).
- Deliberately not listed: errno values. They are system error numbers, not
  exit codes; they can exceed 255 and wrap (even to 0), and they overlap the
  shell-reserved codes. Exiting with an errno is an anti-pattern.
- Bundler's registry runs 4-43 but leaves 30 unassigned; its row is blank.
- Reek's success and failure codes are user-configurable; the defaults are
  shown. (Quirk found in the review: Reek 6.6.0 prints an error for a
  nonexistent source file but exits 0.)

| Code | Name | Meaning | Source |
| ---: | :--- | :--- | :--- |
| 0 | EX_OK | Successful termination. | BSD sysexits.h |
| 0 | EXIT_SUCCESS | Generic success code. | C library (stdlib.h) |
| 0 |  | Program is running or service is OK. | LSB service status |
| 0 | OK | The check passed; the service appears to be functioning properly. | Nagios plugins |
| 0 |  | A line was selected (a match was found). | GNU grep |
| 0 |  | No differences found. | GNU diff |
| 0 |  | Normal termination: end of script, exit, or exit(true). | Ruby (MRI) |
| 0 |  | --help or --version requested (HelpException / VersionException). | help_parser |
| 0 |  | Errno::EPIPE: the output pipe was closed early (e.g. piping to head); treated as success. | Thor |
| 0 |  | No offenses found at or above the fail level. | RuboCop |
| 0 | DEFAULT_SUCCESS_EXIT_CODE | No smells found (default; configurable via --success-exit-code). | Reek |
| 1 | EXIT_FAILURE | Generic failure or unspecified error. | C library (stdlib.h) |
| 1 |  | General or program-defined failure (an outcome, not necessarily an error). | Unix convention |
| 1 |  | Catchall for general errors. | Bash / Advanced Bash-Scripting Guide |
| 1 |  | Generic or unspecified error. | LSB init scripts |
| 1 |  | Program is dead and a /var/run pid file exists. | LSB service status |
| 1 | WARNING | The check was performed, but the service is above a warning threshold or not working properly. | Nagios plugins |
| 1 |  | No lines were selected (no match). | GNU grep |
| 1 |  | Differences found. | GNU diff |
| 1 |  | Uncaught exception of any class, abort, or exit(false); also a bad ruby command-line option (all verified on Ruby 4.0.7). | Ruby (MRI) |
| 1 |  | Generic HelpParserException. | help_parser |
| 1 |  | RuntimeError from a task: a regular, user-facing failure. | Wile |
| 1 |  | Fallback in Bundler::FriendlyErrors: any error that is not a BundlerError exits 1. | Bundler |
| 1 |  | A Thor::Error, when the CLI defines exit_on_failure? as true. | Thor |
| 1 |  | One or more offenses found at or above the fail level. | RuboCop |
| 1 | DEFAULT_ERROR_EXIT_CODE | Reek itself failed to run properly (e.g. an invalid option, or a configuration error). | Reek |
| 2 |  | Command-line usage error, as used by many Unix tools. | Unix convention |
| 2 |  | Misuse of shell builtins. | Bash / Advanced Bash-Scripting Guide |
| 2 |  | Invalid or excess argument(s). | LSB init scripts |
| 2 |  | Program is dead and a /var/lock lock file exists. | LSB service status |
| 2 | EXIT_INVALIDARGUMENT | Invalid or excess arguments. | systemd (systemd.exec) |
| 2 | CRITICAL | The service is not running, or is above a critical threshold. | Nagios plugins |
| 2 |  | An error occurred. | GNU grep |
| 2 |  | Trouble (an error occurred). | GNU diff |
| 2 |  | Abnormal termination: invalid configuration, invalid CLI options, or an internal error. | RuboCop |
| 2 | DEFAULT_FAILURE_EXIT_CODE | Smells found (default; configurable via --failure-exit-code). | Reek |
| 2 |  | Invalid command-line option (measured on Cucumber 11). | Cucumber |
| 3 |  | Unimplemented feature (e.g. reload). | LSB init scripts |
| 3 |  | Program is not running. | LSB service status |
| 3 | EXIT_NOTIMPLEMENTED | Unimplemented feature. | systemd (systemd.exec) |
| 3 | UNKNOWN | The plugin could not determine the status (e.g. invalid arguments or a low-level plugin failure). | Nagios plugins |
| 4 |  | User had insufficient privilege. | LSB init scripts |
| 4 |  | Program or service status is unknown. | LSB service status |
| 4 | EXIT_NOPERMISSION | The user has insufficient privileges. | systemd (systemd.exec) |
| 4 | GemfileError | Error in the Gemfile. | Bundler |
| 5 |  | Program is not installed. | LSB init scripts |
| 5 | EXIT_NOTINSTALLED | The program is not installed. | systemd (systemd.exec) |
| 5 | InstallError | Gem installation failed. | Bundler |
| 6 |  | Program is not configured. | LSB init scripts |
| 6 | EXIT_NOTCONFIGURED | The program is not configured. | systemd (systemd.exec) |
| 6 | SolveFailure | Dependency resolution failed. | Bundler |
| 7 |  | Program is not running. | LSB init scripts |
| 7 | EXIT_NOTRUNNING | The program is not running. | systemd (systemd.exec) |
| 7 | GemNotFound | A gem could not be found. | Bundler |
| 8 | InstallHookError | An install hook failed. | Bundler |
| 9 | RemovedError | A removed feature was used. | Bundler |
| 10 | GemfileNotFound | The Gemfile could not be found. | Bundler |
| 11 | GitError | A git operation failed. | Bundler |
| 12 | DeprecatedError | A deprecated feature was used. | Bundler |
| 13 | PathError | An invalid path was specified. | Bundler |
| 14 | GemspecError | Error in a gemspec. | Bundler |
| 15 | InvalidOption | An invalid option was given. | Bundler |
| 15 |  | Bundler::FriendlyErrors maps a Thor::Error to 15. | Bundler |
| 16 | ProductionError | Production-mode error. | Bundler |
| 17 | HTTPError | An HTTP request failed. | Bundler |
| 18 | RubyVersionMismatch | The Ruby version does not match the Gemfile's requirement. | Bundler |
| 19 | SecurityError | A security check failed. | Bundler |
| 20 | LockfileError | Error in the lockfile. | Bundler |
| 21 | CyclicDependencyError | A cyclic dependency was detected. | Bundler |
| 22 | GemfileLockNotFound | The Gemfile.lock could not be found. | Bundler |
| 23 | PermissionError | A filesystem permission error. | Bundler |
| 24 | GemRequireError | A gem could not be loaded. | Bundler |
| 25 | YamlSyntaxError | YAML syntax error. | Bundler |
| 26 | TemporaryResourceError | A temporary resource error. | Bundler |
| 27 | VirtualProtocolError | A virtual protocol error. | Bundler |
| 28 | OperationNotSupportedError | The operation is not supported. | Bundler |
| 29 | PluginError | A Bundler plugin failed. | Bundler |
| 30 |  |  |  |
| 31 | NoSpaceOnDeviceError | No space left on device. | Bundler |
| 32 | GenericSystemCallError | A generic system call error. | Bundler |
| 33 | ThreadCreationError | A thread could not be created. | Bundler |
| 34 | APIResponseMismatchError | An API response did not match expectations. | Bundler |
| 35 | APIResponseInvalidDependenciesError | An API response contained invalid dependencies. | Bundler |
| 36 | DirectoryRemovalError | A directory could not be removed. | Bundler |
| 37 | ChecksumMismatchError | A gem checksum did not match. | Bundler |
| 38 | InsecureInstallPathError | The install path is insecure. | Bundler |
| 39 | CorruptBundlerInstallError | The Bundler installation is corrupt. | Bundler |
| 40 | InvalidArgumentError | An invalid argument was given. | Bundler |
| 41 | IncorrectLockfileDependencies | The lockfile's dependencies are incorrect. | Bundler |
| 42 | ReadOnlyFileSystemError | The filesystem is read-only. | Bundler |
| 43 | OperationNotPermittedError | The operation is not permitted. | Bundler |
| 44 |  |  |  |
| 45 |  |  |  |
| 46 |  |  |  |
| 47 |  |  |  |
| 48 |  |  |  |
| 49 |  |  |  |
| 50 |  |  |  |
| 51 |  |  |  |
| 52 |  |  |  |
| 53 |  |  |  |
| 54 |  |  |  |
| 55 |  |  |  |
| 56 |  |  |  |
| 57 |  |  |  |
| 58 |  |  |  |
| 59 |  |  |  |
| 60 |  |  |  |
| 61 |  |  |  |
| 62 |  |  |  |
| 63 |  |  |  |
| 64 | EX_USAGE | The command was used incorrectly: wrong number of arguments, a bad flag, or bad syntax in a parameter. (Also EX__BASE, the base value for sysexits error codes.) | BSD sysexits.h |
| 64 | EX_USAGE | UsageError: the command was used incorrectly. | help_parser |
| 64 |  | UsageError: no task matched, or the task was invoked incorrectly. | Wile |
| 65 | EX_DATAERR | The input data was incorrect in some way; use for user data, not system files. | BSD sysexits.h |
| 65 | EX_DATAERR | `qc` failure (`wile order`'s dependency/dependant checks) reaches 65 via a `DATAERR:`-prefixed raise (`lib/wile/autoloads/code_data_function.rb:32`), and the neovim checksum mismatch via `error!(EX_DATAERR, ...)` (`bin/bootstrap_install_neovim:134`). | Wile |
| 66 | EX_NOINPUT | An input file (not a system file) did not exist or was not readable. | BSD sysexits.h |
| 66 | EX_NOINPUT | Bootstrap root gates: a missing project file exits 66 (`lib/wile/utilities.rb:154-160`; the `bootstrap_ruby_rbenv` preamble root check). | Wile |
| 67 | EX_NOUSER | The user or addressee specified did not exist. | BSD sysexits.h |
| 68 | EX_NOHOST | The host specified did not exist. | BSD sysexits.h |
| 69 | EX_UNAVAILABLE | A service is unavailable, or a needed support program or file does not exist. | BSD sysexits.h |
| 69 | EX_UNAVAILABLE | Bootstrap prerequisite gates (a required command, gem, or service missing or too old) and a failed `wile gemcheck` install when the `gem` command itself is missing (`lib/wile/tasks/gemcheck.rb:110-115`); a failed install exits 71. | Wile |
| 70 | EX_SOFTWARE | An internal software error; limit to non-operating-system errors where possible. | BSD sysexits.h |
| 70 | EX_SOFTWARE | SoftwareError / NoMatch: an internal error that should not happen. | help_parser |
| 70 |  | Any other StandardError: treated as an internal software error. | Wile |
| 71 | EX_OSERR | An operating system error, e.g. cannot fork or cannot create a pipe. | BSD sysexits.h |
| 71 | EX_OSERR | Bootstrap child-command failures (apt, `git clone`, `rbenv install`, `gem`/`bundle`, `fish -c`, `chsh`) via `Wile::Utilities#error!` (`lib/wile/utilities.rb:85-88`; e.g. the fish `-c` failure call at `:224`). | Wile |
| 72 | EX_OSFILE | A system file does not exist, cannot be opened, or has some sort of error. | BSD sysexits.h |
| 73 | EX_CANTCREAT | A user-specified output file cannot be created. | BSD sysexits.h |
| 74 | EX_IOERR | An error occurred while doing I/O on some file. | BSD sysexits.h |
| 75 | EX_TEMPFAIL | Temporary failure - not really an error; the user is invited to retry. | BSD sysexits.h |
| 76 | EX_PROTOCOL | The remote system returned something not possible during a protocol exchange. | BSD sysexits.h |
| 77 | EX_NOPERM | Permission denied: insufficient permission to perform the operation. | BSD sysexits.h |
| 78 | EX_CONFIG | Something was found in an unconfigured or misconfigured state. (Also EX__MAX, the maximum listed value.) | BSD sysexits.h |
| 78 | EX_CONFIG | HelpError: the help text (the program's configuration of help_parser) is defective. | help_parser |
| 78 | EX_CONFIG | Bootstrap wrong-state endings, e.g. rbenv configured but the shell not yet restarted (`bin/bootstrap_ruby_rbenv:232,255,339`). | Wile |
| 79 |  |  |  |
| 80 |  |  |  |
| 81 |  |  |  |
| 82 |  |  |  |
| 83 |  |  |  |
| 84 |  |  |  |
| 85 |  |  |  |
| 86 |  |  |  |
| 87 |  |  |  |
| 88 |  |  |  |
| 89 |  |  |  |
| 90 |  |  |  |
| 91 |  |  |  |
| 92 |  |  |  |
| 93 |  |  |  |
| 94 |  |  |  |
| 95 |  |  |  |
| 96 |  |  |  |
| 97 |  |  |  |
| 98 |  |  |  |
| 99 |  |  |  |
| 100 |  |  |  |
| 101 |  |  |  |
| 102 |  |  |  |
| 103 |  |  |  |
| 104 |  |  |  |
| 105 |  |  |  |
| 106 |  |  |  |
| 107 |  |  |  |
| 108 |  |  |  |
| 109 |  |  |  |
| 110 |  |  |  |
| 111 |  |  |  |
| 112 |  |  |  |
| 113 |  |  |  |
| 114 |  |  |  |
| 115 |  |  |  |
| 116 |  |  |  |
| 117 |  |  |  |
| 118 |  |  |  |
| 119 |  |  |  |
| 120 |  |  |  |
| 121 |  |  |  |
| 122 |  |  |  |
| 123 |  |  |  |
| 124 | EX_RETRYFAIL | Reserved in Bash's own internal exit-code definitions. | Bash internals (shell.h) |
| 125 | EX_WEXPCOMSUB | Reserved in Bash's own internal exit-code definitions. | Bash internals (shell.h) |
| 126 |  | Command invoked cannot execute (permission problem or not an executable). | Bash / Advanced Bash-Scripting Guide |
| 126 | EX_NOEXEC | Reserved in Bash's own internal exit-code definitions (also EX_BINARY_FILE, EX_NOINPUT). | Bash internals (shell.h) |
| 126 |  | File found, but it is not an executable utility. | POSIX shell |
| 127 |  | Command not found. | Bash / Advanced Bash-Scripting Guide |
| 127 | EX_NOTFOUND | Reserved in Bash's own internal exit-code definitions. | Bash internals (shell.h) |
| 127 |  | Utility not found. | POSIX shell |
| 128 |  | Invalid argument to exit. | Bash / Advanced Bash-Scripting Guide |
| 129 |  |  |  |
| 130 |  | Script terminated by Control-C (128 + SIGINT). | Bash / Advanced Bash-Scripting Guide |
| 130 |  | Process killed by signal 2 (SIGINT); not an exit code the process chose. | Shell signal report (128 + n) |
| 130 |  | Uncaught Interrupt: the process ends as if killed by SIGINT. | Ruby (MRI) |
| 131 |  |  |  |
| 132 |  |  |  |
| 133 |  |  |  |
| 134 |  |  |  |
| 135 |  |  |  |
| 136 |  |  |  |
| 137 |  | Process killed by signal 9 (SIGKILL); not an exit code the process chose. | Shell signal report (128 + n) |
| 138 |  |  |  |
| 139 |  | Process killed by signal 11 (SIGSEGV); not an exit code the process chose. | Shell signal report (128 + n) |
| 140 |  |  |  |
| 141 |  | Process killed by signal 13 (SIGPIPE); not an exit code the process chose. | Shell signal report (128 + n) |
| 142 |  |  |  |
| 143 |  | Process killed by signal 15 (SIGTERM); not an exit code the process chose. | Shell signal report (128 + n) |
| 144 |  |  |  |
| 145 |  |  |  |
| 146 |  |  |  |
| 147 |  |  |  |
| 148 |  |  |  |
| 149 |  |  |  |
| 150 |  |  |  |
| 151 |  |  |  |
| 152 |  |  |  |
| 153 |  |  |  |
| 154 |  |  |  |
| 155 |  |  |  |
| 156 |  |  |  |
| 157 |  |  |  |
| 158 |  |  |  |
| 159 |  |  |  |
| 160 |  |  |  |
| 161 |  |  |  |
| 162 |  |  |  |
| 163 |  |  |  |
| 164 |  |  |  |
| 165 |  |  |  |
| 166 |  |  |  |
| 167 |  |  |  |
| 168 |  |  |  |
| 169 |  |  |  |
| 170 |  |  |  |
| 171 |  |  |  |
| 172 |  |  |  |
| 173 |  |  |  |
| 174 |  |  |  |
| 175 |  |  |  |
| 176 |  |  |  |
| 177 |  |  |  |
| 178 |  |  |  |
| 179 |  |  |  |
| 180 |  |  |  |
| 181 |  |  |  |
| 182 |  |  |  |
| 183 |  |  |  |
| 184 |  |  |  |
| 185 |  |  |  |
| 186 |  |  |  |
| 187 |  |  |  |
| 188 |  |  |  |
| 189 |  |  |  |
| 190 |  |  |  |
| 191 |  |  |  |
| 192 |  |  |  |
| 193 |  |  |  |
| 194 |  |  |  |
| 195 |  |  |  |
| 196 |  |  |  |
| 197 |  |  |  |
| 198 |  |  |  |
| 199 |  |  |  |
| 200 | EXIT_CHDIR | Changing to the requested working directory failed. | systemd (systemd.exec) |
| 201 | EXIT_NICE | Failed to set up process scheduling priority (nice level). | systemd (systemd.exec) |
| 202 | EXIT_FDS | Failed to close unwanted file descriptors, or to adjust passed file descriptors. | systemd (systemd.exec) |
| 203 | EXIT_EXEC | Process execution failed (the execve system call); usually a missing or non-accessible executable. | systemd (systemd.exec) |
| 204 | EXIT_MEMORY | Failed to perform an action due to memory shortage. | systemd (systemd.exec) |
| 205 | EXIT_LIMITS | Failed to adjust resource limits. | systemd (systemd.exec) |
| 206 | EXIT_OOM_ADJUST | Failed to adjust the OOM setting. | systemd (systemd.exec) |
| 207 | EXIT_SIGNAL_MASK | Failed to set the process signal mask. | systemd (systemd.exec) |
| 208 | EXIT_STDIN | Failed to set up standard input. | systemd (systemd.exec) |
| 209 | EXIT_STDOUT | Failed to set up standard output. | systemd (systemd.exec) |
| 210 | EXIT_CHROOT | Failed to change root directory. | systemd (systemd.exec) |
| 211 | EXIT_IOPRIO | Failed to set up IO scheduling priority. | systemd (systemd.exec) |
| 212 | EXIT_TIMERSLACK | Failed to set up timer slack. | systemd (systemd.exec) |
| 213 | EXIT_SECUREBITS | Failed to set process secure bits. | systemd (systemd.exec) |
| 214 | EXIT_SETSCHEDULER | Failed to set up CPU scheduling. | systemd (systemd.exec) |
| 215 | EXIT_CPUAFFINITY | Failed to set up CPU affinity. | systemd (systemd.exec) |
| 216 | EXIT_GROUP | Failed to determine or change group credentials. | systemd (systemd.exec) |
| 217 | EXIT_USER | Failed to determine or change user credentials, or to set up user namespacing. | systemd (systemd.exec) |
| 218 | EXIT_CAPABILITIES | Failed to drop capabilities, or apply ambient capabilities. | systemd (systemd.exec) |
| 219 | EXIT_CGROUP | Setting up the service control group failed. | systemd (systemd.exec) |
| 220 | EXIT_SETSID | Failed to create a new process session. | systemd (systemd.exec) |
| 221 | EXIT_CONFIRM | Execution has been cancelled by the user. | systemd (systemd.exec) |
| 222 | EXIT_STDERR | Failed to set up standard error output. | systemd (systemd.exec) |
| 223 |  |  |  |
| 224 | EXIT_PAM | Failed to set up a PAM session. | systemd (systemd.exec) |
| 225 | EXIT_NETWORK | Failed to set up network namespacing. | systemd (systemd.exec) |
| 226 | EXIT_NAMESPACE | Failed to set up mount, UTS, or IPC namespacing. | systemd (systemd.exec) |
| 227 | EXIT_NO_NEW_PRIVILEGES | Failed to disable new privileges. | systemd (systemd.exec) |
| 228 | EXIT_SECCOMP | Failed to apply system call filters. | systemd (systemd.exec) |
| 229 | EXIT_SELINUX_CONTEXT | Determining or changing the SELinux context failed. | systemd (systemd.exec) |
| 230 | EXIT_PERSONALITY | Failed to set up an execution domain (personality). | systemd (systemd.exec) |
| 231 | EXIT_APPARMOR_PROFILE | Failed to prepare changing the AppArmor profile. | systemd (systemd.exec) |
| 232 | EXIT_ADDRESS_FAMILIES | Failed to restrict address families. | systemd (systemd.exec) |
| 233 | EXIT_RUNTIME_DIRECTORY | Setting up the runtime directory failed. | systemd (systemd.exec) |
| 234 |  |  |  |
| 235 | EXIT_CHOWN | Failed to adjust socket ownership (socket units only). | systemd (systemd.exec) |
| 236 | EXIT_SMACK_PROCESS_LABEL | Failed to set the SMACK label. | systemd (systemd.exec) |
| 237 | EXIT_KEYRING | Failed to set up the kernel keyring. | systemd (systemd.exec) |
| 238 | EXIT_STATE_DIRECTORY | Failed to set up the unit's state directory. | systemd (systemd.exec) |
| 239 | EXIT_CACHE_DIRECTORY | Failed to set up the unit's cache directory. | systemd (systemd.exec) |
| 240 | EXIT_LOGS_DIRECTORY | Failed to set up the unit's logging directory. | systemd (systemd.exec) |
| 241 | EXIT_CONFIGURATION_DIRECTORY | Failed to set up the unit's configuration directory. | systemd (systemd.exec) |
| 242 | EXIT_NUMA_POLICY | Failed to set up the unit's NUMA memory policy. | systemd (systemd.exec) |
| 243 | EXIT_CREDENTIALS | Failed to set up the unit's credentials. | systemd (systemd.exec) |
| 244 |  |  |  |
| 245 | EXIT_BPF | Failed to apply BPF restrictions. | systemd (systemd.exec) |
| 246 |  |  |  |
| 247 |  |  |  |
| 248 |  |  |  |
| 249 |  |  |  |
| 250 |  |  |  |
| 251 |  |  |  |
| 252 |  |  |  |
| 253 |  |  |  |
| 254 |  |  |  |
| 255 |  | Exit status out of range. | Bash / Advanced Bash-Scripting Guide |
