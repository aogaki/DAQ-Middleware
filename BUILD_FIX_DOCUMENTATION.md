# DAQ-Middleware Build Fix Documentation

## Date
2025-10-14

## Environment
- **OS**: Linux Mint 22.1 (Xia) - based on Ubuntu 24.04 (Noble)
- **Kernel**: Linux 6.8.0-78-generic
- **OpenRTM-aist Version**: 2.1.0 (installed at `/usr/local`)
- **Build System**: GNU Make

## Original Problem

The repository failed to build with the following error:

```
/bin/sh: 1: rtm-config: not found
/bin/sh: 1: rtm-skelwrapper: not found
```

The build system was looking for OpenRTM-aist 1.x tools (`rtm-config`, `rtm-skelwrapper`) but the system has OpenRTM-aist 2.x installed (`rtm2-config`, `rtm2-skelwrapper`).

## Root Causes Identified

### 1. Missing Linux Mint OS Detection
**Location**: `Distributions.mk`

**Problem**: Linux Mint (OS ID: `linuxmint`) was not recognized in the distribution detection logic, causing the build system to fall back to "Unknown" defaults with `USE_OPENRTM_AIST_VERSION = 1`.

**Investigation**:
```bash
cat /etc/os-release
# Shows: ID=linuxmint
```

### 2. OpenRTM-aist Version Mismatch
**Location**: Build system configuration

**Problem**: The system has OpenRTM-aist 2.x installed:
```bash
which rtm2-config rtm2-skelwrapper
# /usr/local/bin/rtm2-config
# /usr/local/bin/rtm2-skelwrapper
```

But the build system was hardcoded to use version 1.x commands.

### 3. Missing Include Paths
**Location**: `src/mk/comp.mk.in`

**Problem**: `rtm2-config --cflags` returns empty string, causing compilation errors:
```
fatal error: rtm/config_rtc.h: No such file or directory
fatal error: SDOPackage.hh: No such file or directory
```

**Investigation**:
```bash
rtm2-config --cflags
# Returns: (empty)

rtm2-config --rtm-includedir
# Returns: /usr/local/include/openrtm-2.1

rtm2-config --coil-includedir
# Returns: /usr/local/include/coil-2.1

rtm2-config --rtm-idldir
# Returns: /usr/local/include/openrtm-2.1/rtm/idl
```

### 4. Malformed Linker Flags
**Location**: `src/mk/comp.mk.in`

**Problem**: `rtm2-config --libs` returns malformed flags:
```bash
rtm2-config --libs
# Returns: -L/usr/local/lib -lpthread dl rt Threads::Threads -lomniDynamic4 -lomniORB4 -lomnithread -lRTC2 -lrtmCamera -lrtmManipulator
```

Issues:
- `dl` and `rt` missing `-l` prefix (should be `-ldl` and `-lrt`)
- `Threads::Threads` is a CMake target name, not a linker flag
- `-lrtmCamera` and `-lrtmManipulator` don't exist on this system

Linking errors:
```
/usr/bin/ld: cannot find dl: No such file or directory
/usr/bin/ld: cannot find rt: No such file or directory
/usr/bin/ld: cannot find Threads::Threads: No such file or directory
```

## Solutions Applied

### Solution 1: Add Linux Mint Detection

**File**: `Distributions.mk`

**Location**: After the Ubuntu section (~line 203)

**Changes**:
```makefile
########## Linux Mint ##########
ifeq ($(strip $(OS)),linuxmint)
    WWW_DOCUMENT_ROOT = /var/www
    HTTPD_CONF_DIR    = /etc/apache2/conf.d
    USE_MOD_WSGI      = 1
    USE_PYTHON3       = 1
    PYTHON_EXEC_FILE  = python3
    PYTHON_CONFIG     = python3-config
    PYTHON_SITELIB   = /usr/lib/python3/dist-packages
    USE_OPENRTM_AIST_VERSION = 2
endif
```

**Rationale**: Linux Mint is based on Ubuntu/Debian, so it uses the same configuration. The key setting is `USE_OPENRTM_AIST_VERSION = 2` which tells the build system to use `rtm2-config` and `rtm2-skelwrapper`.

### Solution 2: Fix Include Paths

**File**: `src/mk/comp.mk.in`

**Location**: Line 31 (CXXFLAGS definition)

**Original**:
```makefile
CXXFLAGS += -g -O2 -Wall $(shell @RTM_CONFIG@ --cflags)
```

**Modified**:
```makefile
CXXFLAGS += -g -O2 -Wall $(shell @RTM_CONFIG@ --cflags) -I$(shell @RTM_CONFIG@ --rtm-includedir) -I$(shell @RTM_CONFIG@ --coil-includedir) -I$(shell @RTM_CONFIG@ --rtm-idldir)
```

**Rationale**: Since `rtm2-config --cflags` returns empty, we explicitly add the required include directories:
- `--rtm-includedir`: Main OpenRTM headers (`/usr/local/include/openrtm-2.1`)
- `--coil-includedir`: COIL library headers (`/usr/local/include/coil-2.1`)
- `--rtm-idldir`: IDL-generated headers (`/usr/local/include/openrtm-2.1/rtm/idl`)

### Solution 3: Fix Linker Flags

**File**: `src/mk/comp.mk.in`

**Location**: Lines 32-33 (LDFLAGS definition)

**Original**:
```makefile
LDFLAGS  += $(shell @RTM_CONFIG@ --libs)
```

**Modified**:
```makefile
# Filter out malformed entries from rtm2-config --libs (Threads::Threads, dl, rt without -l prefix, and missing libs)
LDFLAGS  += $(shell @RTM_CONFIG@ --libs | sed 's/Threads::Threads//g; s/ dl / -ldl /g; s/ rt / -lrt /g' | sed 's/-lrtmCamera//g; s/-lrtmManipulator//g')
```

**Rationale**: We use `sed` to fix the malformed output:
1. Remove `Threads::Threads` (CMake target, not a linker flag)
2. Convert ` dl ` to ` -ldl ` (add proper `-l` prefix)
3. Convert ` rt ` to ` -lrt ` (add proper `-l` prefix)
4. Remove `-lrtmCamera` and `-lrtmManipulator` (optional libraries not installed)

### Solution 4: Fix Parallel Build Race Conditions

**Date Applied**: 2025-10-15

**Problem**: Sequential builds (`make`) worked correctly, but parallel builds (`make -j16`) failed with errors like:
```
No such file or directory: ../mk/comp.mk
fatal error: autogen/DAQServiceSkel.cpp: No such file or directory
```

**Root Cause**: Missing dependencies in the Makefile system caused race conditions where:
1. `DaqOperator` tried to include `comp.mk` before `mk/` subdirectory generated it
2. Object file compilation started before `.depend` target generated IDL source files
3. Generated object files used implicit rules that didn't know about code generation dependencies

#### Fix 4.1: Add Subdirectory Ordering Dependencies

**File**: `src/Makefile`

**Location**: After line 14 (after `.PHONY` declaration, before `all:` target)

**Changes**:
```makefile
# Explicit ordering for parallel builds
DaqOperator: mk
DaqComponent: mk
```

**Rationale**: Ensures the `mk` subdirectory completes (generating `comp.mk`) before `DaqOperator` and `DaqComponent` start building. Without this, all subdirectories build in parallel and `DaqOperator/Makefile` fails when trying to include non-existent `../mk/comp.mk`.

#### Fix 4.2: Make Object Files Depend on Code Generation

**File**: `src/mk/comp.mk.in`

**Location**: After line 68 (after `.depend:` target)

**Changes**:
```makefile
# Ensure all object files wait for code generation to complete
$(OBJS): .depend
```

**Rationale**: The original rule `$(COMP_NAME)Comp: .depend $(OBJS)` allowed Make to build `.depend` and `$(OBJS)` in parallel. This caused compilation to start before IDL files were generated. The new rule forces all object files to wait for `.depend` to complete.

#### Fix 4.3: Add Explicit Rules for Generated Object Files

**File**: `src/mk/comp.mk.in`

**Location**: Lines 99-105 (replaced commented line 98)

**Original** (commented out):
```makefile
#$(AUTO_GEN_DIR)/DAQServiceSkel.o: $(AUTO_GEN_DIR)/DAQServiceSkel.cpp $(AUTO_GEN_DIR)/DAQServiceSkel.h
```

**Modified**:
```makefile
# Explicit rules for generated object files
# Note: Source files are created by .depend target, so we only declare .depend as prerequisite
$(AUTO_GEN_DIR)/DAQServiceSkel.o: .depend
	$(CXX) $(CXXFLAGS) $(CPPFLAGS) -c -o $@ $(AUTO_GEN_DIR)/DAQServiceSkel.cpp

$(AUTO_GEN_DIR)/DAQServiceSVC_impl.o: DAQServiceSVC_impl.cpp .depend
	$(CXX) $(CXXFLAGS) $(CPPFLAGS) -c -o $@ $<
```

**Rationale**: Provides explicit compilation recipes for auto-generated object files. Without these rules, Make uses implicit pattern rules that don't understand the dependency on `.depend`, allowing compilation to race with code generation.

**Technical Details**:

The parallel build failures occurred due to three distinct race conditions:

1. **Race #1: comp.mk Generation vs DaqOperator Build**
   - Without ordering: `mk/` and `DaqOperator/` start simultaneously
   - `DaqOperator/Makefile` includes `../mk/comp.mk` immediately
   - If `mk/Makefile` hasn't generated `comp.mk` yet → "No such file or directory"

2. **Race #2: Code Generation vs Compilation**
   - With `-j16`, Make processes `$(COMP_NAME)Comp: .depend $(OBJS)` in parallel
   - Job 1: Runs `.depend` recipe (3-5 seconds to generate IDL files)
   - Jobs 2-17: Try to compile object files immediately
   - Jobs 2-17 fail because source files don't exist yet

3. **Race #3: Missing Explicit Object Rules**
   - `autogen/DAQServiceSkel.o` uses implicit rule `%.o: %.cpp`
   - Implicit rule doesn't know about `.depend` dependency
   - Make thinks it can compile as soon as it knows the object is needed
   - Races with `.depend` target that creates the source file

**Why Sequential Builds Worked**:
- Subdirectories processed left-to-right: `mk` before `DaqOperator`
- Prerequisites processed serially: `.depend` before `$(OBJS)`
- Timing masked the missing dependencies

**Why Parallel Builds Failed**:
- All subdirectories and prerequisites started simultaneously
- Race conditions exposed missing dependency declarations
- 16 parallel jobs overwhelmed the implicit ordering

## Verification

### Sequential Build Test
```bash
make clean
make
```

**Result**: Build completed successfully with no errors.

### Parallel Build Test
```bash
make clean
make -j16
```

**Result**: Build completed successfully with no errors or race conditions. Multiple test iterations confirmed reliable parallel builds.

### Binary Verification
```bash
ls -lh src/DaqOperator/DaqOperatorComp
# -rwxrwxr-x 1 aogaki aogaki 4.5M Oct 14 13:24 src/DaqOperator/DaqOperatorComp
```

**Result**: Main executable created successfully (4.5MB).

### Build Output Summary
```
✓ All libraries compiled successfully
✓ DaqOperatorComp binary created
✓ No compilation errors
✓ No linker errors
✓ Build system correctly detects OpenRTM-aist 2.x
✓ Parallel builds (make -j16) work reliably
✓ No race conditions in parallel builds
```

## Files Modified

### 2025-10-14: OpenRTM-aist 2.x Compatibility Fixes

1. **Distributions.mk**
   - Added Linux Mint OS detection
   - Set `USE_OPENRTM_AIST_VERSION = 2`

2. **src/mk/comp.mk.in**
   - Added explicit include paths using `rtm2-config --rtm-includedir`, `--coil-includedir`, `--rtm-idldir`
   - Fixed linker flags to work around `rtm2-config --libs` bugs

### 2025-10-15: Parallel Build Race Condition Fixes

3. **src/Makefile**
   - Added explicit subdirectory ordering dependencies (`DaqOperator: mk`, `DaqComponent: mk`)
   - Ensures `comp.mk` is generated before component builds start

4. **src/mk/comp.mk.in** (additional changes)
   - Added `$(OBJS): .depend` rule to prevent compilation before code generation
   - Added explicit rules for generated object files (`DAQServiceSkel.o`, `DAQServiceSVC_impl.o`)

## Notes

### Pre-existing Patches
The following patches were already applied to the codebase:
- **src/DaqComponent/DaqComponentBase.h**: Contains `#if RTM_MAJOR_VERSION` conditionals for API compatibility between OpenRTM-aist 1.x and 2.x
- **src/mk/comp.mk.in**: Template system with `@RTM_CONFIG@` and `@RTM_SKELWRAPPER@` placeholders
- **src/mk/Makefile**: Logic to generate `comp.mk` from template based on `USE_OPENRTM_AIST_VERSION`
- **src/Makefile**: Fixed build order (mk before DaqOperator)

### OpenRTM-aist 2.x Configuration Issues
The `rtm2-config` script has known issues:
- `--cflags` returns empty (should return include paths)
- `--libs` returns malformed flags (CMake artifacts, missing `-l` prefixes)

These appear to be bugs in the OpenRTM-aist 2.x installation. Our fixes work around these issues.

### Future Considerations
If OpenRTM-aist fixes their `rtm2-config` script:
1. The include path workaround can be removed if `--cflags` starts working
2. The linker flag filtering can be removed if `--libs` returns proper flags

However, these workarounds should be harmless even if the script is fixed.

## References

### Issue Directory
The `issue/` directory contains several patch files that were analyzed:
- `DAQ-Middleware.OpenRTM-aist-3.patch.txt`: Comprehensive patch (most changes already applied)
- `DaqComponentBase.h.RTM1-RTM2.patch.txt`: API compatibility patch (already applied)
- `DAQ-Middleware-2.rev1.patch.txt`: AlmaLinux support and changes for RTM 2.x

### Useful Commands
```bash
# Check OS detection
. /etc/os-release; echo $ID

# Check OpenRTM-aist installation
rtm2-config --version
rtm2-config --prefix
rtm2-config --rtm-includedir
rtm2-config --libs

# Clean build
make clean

# Sequential build
make

# Parallel build (16 jobs)
make -j16

# Parallel build (use all available cores)
make -j

# Check build status
echo $?

# Test parallel build reliability (run multiple times)
for i in {1..5}; do make clean && make -j16 && echo "Build $i: SUCCESS" || echo "Build $i: FAILED"; done
```

## Conclusion

The build now works successfully on Linux Mint 22.1 with OpenRTM-aist 2.1.0. All fixes applied are:

1. **OpenRTM-aist 2.x Compatibility** (2025-10-14):
   - Linux Mint OS detection
   - Workarounds for `rtm2-config` bugs (empty `--cflags`, malformed `--libs`)
   - Explicit include paths and filtered linker flags

2. **Parallel Build Support** (2025-10-15):
   - Fixed race conditions in Makefile dependencies
   - Sequential builds (`make`) continue to work
   - Parallel builds (`make -j16` or `make -j`) now work reliably
   - Significantly reduced build times on multi-core systems

The fixes are minimal, focused, and work around known issues in the OpenRTM-aist 2.x configuration scripts. The repository is now ready for efficient development and use with full parallel build support.
