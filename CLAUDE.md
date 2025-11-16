# MySQL-SNMP Agent - AI Assistant Guide

## Project Overview

**mysql-snmp** is a MySQL monitoring agent that exposes MySQL server metrics via SNMP (Simple Network Management Protocol). It acts as a Net-SNMP subagent, connecting to MySQL servers and publishing internal statistics for network monitoring systems.

### Key Facts
- **Language**: Perl
- **Version**: v1.2_01
- **License**: GPL v2
- **Original Author**: Brice Figureau (brice.figureau@daysofwonder.com)
- **Based on**: Baron Schwartz's MySQL Cacti Templates (InnoDB parsing code)
- **Type**: SNMP AgentX subagent daemon

## Repository Structure

```
mysql-snmp/
├── mysql-snmp              # Main Perl daemon script (executable)
├── MYSQL-SERVER-MIB.txt    # SNMP MIB definition file
├── Makefile                # Build and installation targets
├── README                  # User documentation
├── my.cnf                  # Sample MySQL config file
├── mysql-snmp.1            # Man page
├── COPYING                 # GPL v2 license
├── debian/                 # Debian packaging files
│   ├── init.d             # Debian init script
│   ├── control            # Package metadata
│   ├── rules              # Build rules
│   └── mysql-snmp-default # Default configuration
├── redhat/                 # RedHat/CentOS packaging
│   ├── mysql-snmp.spec    # RPM spec file
│   ├── mysql-snmp.init    # RedHat init script
│   └── mysql-snmp.sysconfig # Default sysconfig
├── opennms/                # OpenNMS integration
│   ├── mysql.datacollection-config.xml
│   ├── mysql.snmp-graph.properties
│   └── tools/             # Conversion utilities
│       ├── cacti2MIB.pl
│       └── cacti2opennms.pl
└── tests/                  # Test suite
    ├── test.pl            # Unit tests
    └── data/              # Test data files
```

## Architecture & How It Works

### Core Components

1. **InnoDBParser Package** (`mysql-snmp:30-394`)
   - Parses `SHOW INNODB STATUS` output
   - Extracts metrics from various InnoDB sections:
     - Semaphores (spin waits, OS waits)
     - Transactions (active, locked, current)
     - File I/O (reads, writes, fsyncs, pending operations)
     - Insert Buffer & Adaptive Hash Index
     - Log (writes, flushes, LSN tracking)
     - Buffer Pool & Memory
     - Row Operations
   - Uses `Math::BigInt` with GMP for 64-bit number handling

2. **Main Agent Package** (`mysql-snmp:396-1109`)
   - Connects to MySQL via DBI/DBD::mysql
   - Registers with Net-SNMP as AgentX subagent
   - Periodically refreshes MySQL metrics
   - Handles SNMP GET/GETNEXT requests
   - Supports daemonization

### Key Functions

- **`fetch_mysql_data()`** (`mysql-snmp:673-866`): Core data collection function
  - Executes `SHOW GLOBAL STATUS`, `SHOW VARIABLES`
  - Optionally queries `SHOW SLAVE STATUS`, `SHOW MASTER LOGS`, `SHOW PROCESSLIST`
  - Parses InnoDB status
  - Computes derived metrics

- **`refresh_status()`** (`mysql-snmp:873-904`): Periodic refresh with caching
  - Refreshes every N seconds (default: 300)
  - Updates global status hash

- **`my_snmp_handler()`** (`mysql-snmp:958-1014`): SNMP request handler
  - Handles MODE_GET and MODE_GETNEXT
  - Maps OIDs to metric names
  - Returns values with correct ASN types

### Data Flow

```
MySQL Server
    ↓ (DBI connection)
SHOW STATUS / SHOW INNODB STATUS / etc.
    ↓ (parsing)
Global status hash (%global_status)
    ↓ (OID mapping)
SNMP requests → AgentX → Response
    ↓
Network monitoring system (OpenNMS, Nagios, etc.)
```

### OID Structure

- Base OID: `1.3.6.1.4.1.20267.200.1` (configurable via `--oid`)
- Each metric: `<base>.<index>.0` where index is 1-150
- 150 metrics total mapped in `@newkeys` and `@oldkeys` arrays
- Type definitions in `@types` array (Counter32, Counter64, Gauge32)

## Technology Stack

### Dependencies

**Required Perl Modules:**
- `NetSNMP::OID`, `NetSNMP::agent`, `NetSNMP::ASN` - SNMP agent functionality
- `DBI` and `DBD::mysql` - MySQL database connectivity
- `Unix::Syslog` - System logging
- `Math::BigInt` (with GMP library preferred) - Large number handling
- `Getopt::Long`, `Pod::Usage` - CLI argument parsing
- `POSIX` - Daemon functionality

**External Requirements:**
- Net-SNMP version 5.4.3 or better (for correct 64-bit counter support)
- MySQL server (any version with SHOW STATUS support)
- Running `snmpd` daemon with AgentX enabled

## Configuration

### Command-Line Options

```bash
mysql-snmp [options]

Connection:
  -h, --host HOST          MySQL host (default: localhost)
  -P, --port PORT          MySQL port (default: 3306)
  -u, --user USER          MySQL username
  -p, --password PASS      MySQL password
  -c, --config FILE        Read MySQL config from FILE (my.cnf format)

Features:
  -m, --master             Check master (binary log space)
  -s, --slave              Check slave (replication lag, status)
  -b, --heartbeat DB.TABLE Use mk-heartbeat table for lag
  -i, --innodb             Parse InnoDB status (default: enabled)
  -l, --process-list       Enable process list state tracking

Agent:
  -o, --oid OID            Base OID (default: 1.3.6.1.4.1.20267.200.1)
  -r, --refresh INT        Refresh interval in seconds (default: 300)
  --daemon-pid FILE        PID file location
  -n, --no-daemon          Don't daemonize (foreground mode)
  -v, --verbose            Verbose logging
```

### Configuration Files

**MySQL Connection** (`my.cnf` format):
```ini
[client]
host=dbserver
port=3306
user=monitor
password=secret
```

**Net-SNMP** (`/etc/snmp/snmpd.conf`):
```
master agentx
agentXPerms 0660 0550 nobody snmp  # Adjust permissions as needed
```

### Debian Configuration
- Default config: `/etc/default/mysql-snmp`
- Init script: `/etc/init.d/mysql-snmp`
- PID file: `/var/run/mysql-snmp.pid`

## Development Workflows

### Testing

Run unit tests:
```bash
cd tests
perl test.pl
```

Tests validate:
- `InnoDBParser::make_bigint()` - 64-bit number conversion
- `InnoDBParser::tonum()` - Number extraction
- `InnoDBParser::parse_innodb_status()` - Full InnoDB parsing with test data

Test data location: `tests/data/`

### Building Packages

**Debian/Ubuntu:**
```bash
dpkg-buildpackage -rfakeroot -uc -b
sudo dpkg -i ../mysql-snmp_*.deb
```

**RedHat/CentOS:**
```bash
rpmbuild -ba redhat/mysql-snmp.spec
```

### Manual Installation

```bash
sudo make install DESTDIR=/
```

Installs to:
- `/usr/sbin/mysql-snmp` - Main executable
- `/usr/share/snmp/mibs/MYSQL-SERVER-MIB.txt` - MIB file
- `/usr/share/man/man1/mysql-snmp.1.gz` - Man page

### Running in Development

```bash
# Foreground mode with verbose output
./mysql-snmp -c my.cnf -n -v

# Test specific features
./mysql-snmp -h localhost -u root -p password -s -m -l -n -v
```

## Code Conventions & Style

### Perl Style
- Uses `strict` and `warnings`
- Lexical scoping with `my`
- Object-oriented with blessed hashes (InnoDBParser)
- POD documentation embedded in main script

### Variable Naming
- `%global_status` - Global hash of current metrics
- `$global_last_refresh` - Timestamp of last refresh
- `%oids` - OID to name mapping hash
- `@newkeys` - SNMP MIB object names (camelCase, e.g., `myKeyReadRequests`)
- `@oldkeys` - MySQL internal names (snake_case, e.g., `Key_read_requests`)
- `@types` - SNMP ASN.1 types for each metric

### Error Handling
- Database errors logged via syslog with `LOG_CRIT`
- `$error` flag tracks connection state
- Returns `SNMP_ERR_NOSUCHNAME` when in error state or metric unavailable

### Logging
- Uses `Unix::Syslog` with facility `LOG_DAEMON`
- Levels: `LOG_INFO`, `LOG_CRIT`, `LOG_DEBUG`
- Debug output also to STDERR when `-v` specified

## Key Metrics Exposed

The agent exposes 150 metrics across categories:

1. **InnoDB Internals** (1-36, 125-150)
   - Buffer pool, transactions, locks, I/O, log, memory

2. **MySQL Status Variables** (37-60, 75-108)
   - Connections, threads, queries, tables, network bytes

3. **Replication** (61-64, 104, 107)
   - Slave lag, running status, relay log space, binary log space

4. **Query Cache** (65-74)
   - Hits, inserts, memory, blocks

5. **Query Types & Performance** (75-96)
   - COM_* counters, SELECT patterns, sorts, temp tables

6. **Process List States** (109-124)
   - Thread states when `--process-list` enabled

## Common AI Assistant Tasks

### Adding New Metrics

1. Add MySQL variable/status name to `@oldkeys` array
2. Add corresponding SNMP name to `@newkeys` array (same index)
3. Add ASN.1 type to `@types` array (same index)
4. Update MIB file `MYSQL-SERVER-MIB.txt` with new OID definition
5. If data requires parsing, update `fetch_mysql_data()` or `InnoDBParser`

### Debugging Connection Issues

Check:
1. MySQL credentials in config file
2. MySQL user has required privileges: `SHOW STATUS`, `SHOW VARIABLES`, `SHOW INNODB STATUS`
3. For replication: `REPLICATION CLIENT` privilege
4. Net-SNMP agentX socket permissions (`agentXPerms` in snmpd.conf)
5. Logs in syslog (typically `/var/log/daemon.log` or `/var/log/messages`)

### Modifying Refresh Behavior

- Default refresh interval: 300 seconds
- Located in `%opt` hash initialization (`mysql-snmp:415-426`)
- Controlled by `--refresh` option
- Refresh logic in `refresh_status()` function with time-based caching

### Understanding OID Mapping

The OID to metric mapping occurs in three arrays:
1. `@oldkeys` - Internal MySQL/InnoDB names
2. `@newkeys` - SNMP MIB object names
3. `@types` - SNMP data types

All three must maintain same index alignment. The `fetch_mysql_data()` function returns data keyed by `@newkeys` names, which are then mapped to OIDs in the `%oids` hash structure.

## Integration Points

### OpenNMS
- Data collection config: `opennms/mysql.datacollection-config.xml`
- Graph definitions: `opennms/mysql.snmp-graph.properties`
- Conversion tools: `opennms/tools/cacti2*.pl`

### Nagios/Icinga
- Use standard SNMP checks with custom OIDs
- Example: `check_snmp -H host -o 1.3.6.1.4.1.20267.200.1.64.0` (slave lag)

### Custom Monitoring
- Query via `snmpget` or `snmpwalk`
- Install MIB: `export MIBS=+MYSQL-SERVER-MIB`
- Use symbolic names: `snmpget -v2c -c public host mySlavelag.0`

## Security Considerations

1. **MySQL Credentials**: Store in protected config file, not command line
2. **SNMP Access**: Use SNMP v3 with authentication when possible
3. **File Permissions**: PID file and config should be readable only by daemon user
4. **MySQL Privileges**: Use read-only monitoring user with minimal grants
5. **AgentX Socket**: Restrict access via filesystem permissions

## Troubleshooting Guide

### Agent Won't Start
- Check Net-SNMP version: `snmpd -v` (need ≥5.4.3)
- Verify agentX enabled: `grep agentx /etc/snmp/snmpd.conf`
- Check PID file location is writable
- Review logs: `tail -f /var/log/syslog | grep mysql-snmp`

### No Data Returned
- Verify MySQL connection: Test with same credentials manually
- Check refresh hasn't occurred: First data available after `--refresh` seconds
- Enable verbose mode: `-v` flag to see detailed logging
- Test OID range: `snmpwalk -v2c -c public localhost 1.3.6.1.4.1.20267.200.1`

### Incorrect Values
- Compare with direct MySQL query: `SHOW GLOBAL STATUS`
- Check data type matches metric nature (Counter vs Gauge)
- For InnoDB: Verify `have_innodb = YES` in MySQL
- For replication: Verify `--slave` flag used and slave is running

## Related Documentation

- **Net-SNMP**: http://www.net-snmp.org/
- **Baron Schwartz's MySQL Tools**: https://github.com/baron/mysql-cacti-templates
- **mk-heartbeat**: Part of Percona Toolkit for accurate replication lag
- **SNMP MIB RFC**: RFC 2578 (Structure of Management Information)

## Version History & Maintenance

Current version: **v1.2_01**

The project appears inactive with last significant commits several years ago. When making changes:

1. Maintain backward compatibility with OID assignments
2. Test with multiple MySQL versions (5.x, 8.x)
3. Verify both traditional and InnoDB plugin status formats
4. Update both Debian and RedHat packaging
5. Update MIB file version and revision dates
6. Add tests for new parsing logic

## Quick Reference for AI Assistants

**Most frequently modified files:**
- `mysql-snmp` - Main logic
- `MYSQL-SERVER-MIB.txt` - MIB definitions
- `debian/changelog` - Version history

**Critical arrays to keep synchronized:**
- `@oldkeys`, `@newkeys`, `@types` - Must have same length and aligned indexes

**Common code locations:**
- MySQL data collection: Line 673-866
- InnoDB parsing: Line 44-368
- SNMP handler: Line 958-1014
- OID registration: Line 1074-1086

**Testing checklist:**
1. Run `tests/test.pl`
2. Start agent with `-n -v` flags
3. Test with `snmpwalk` command
4. Verify all 150 OIDs return values
5. Check syslog for errors

---

*This document provides comprehensive guidance for AI assistants working with the mysql-snmp codebase. Always verify against actual code when making modifications.*
