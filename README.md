# openflexo-opc-ua — OPC UA technology adapter

**Status:** Active <!-- Active · Frozen · POC · Deprecated · Retired: same as TA-CATALOG.md -->

Connects FML to OPC UA servers: namespaces and nodes are browsed live and node values read.

| | |
|---|---|
| Technology | OPC UA, through Eclipse Milo |
| Libraries | `dictionary-manager` 0.6.16, `dictionary-reader` 0.6.16, `sdk-client` 0.6.16, `sdk-server` 0.6.16, `annotations` 26.1.0, `jcl-over-slf4j` 2.0.20, `slf4j-jdk14` 2.0.20 |
| Family | `SVC` · `R` (see the classification of `openflexo-technology-adapters/TA-CATALOG.md`) |
| Resource factories | `OPCServerResourceFactory` (.opcua) |
| Test resource center | `http://openflexo.org/opc-ua-test` |

## FML surface

| Model slot | FML name | Roles | Edition actions and behaviours | Fetch requests |
|---|---|---|---|---|
| `OPCServerModelSlot` | `OPCServerModelSlot` | `OPCNamespaceRole`, `OPCNodeRole` | `AddOPCNode`, `GetValue` | `SelectOPCNode`, `SelectUniqueOPCNode` |

## Example

VirtualModels of the test resource center, for instance `TestResourceCenter/MinimalServer.fml/MinimalServer.fml` (80 lines).

Scripts: `opc-ua-ta-test-rc/…/TestResourceCenter/AutomatedTests/`.

## Modules

| Module | Content |
|---|---|
| `opc-ua-ta` | adapter, model slots, resources, domain model, dictionaries |
| `opc-ua-ta-ui` | controller, icons, module views, inspectors |
| `opc-ua-ta-test` | tests |
| `opc-ua-ta-test-rc` | test resource center |

## Build and test

From `openflexo-dev` (local sources of the whole platform):

    ./gradlew --continue :openflexo-opc-ua:opc-ua-ta-test:cleanTest :openflexo-opc-ua:opc-ua-ta-test:test

Tests run with `ignoreFailures = true`: read the `Results:` line, not the exit status.

## Known defects and backlog

- Known defects: [KNOWN_DEFECTS.md](KNOWN_DEFECTS.md) (`OPCUA-D-<n>`), fixed ones in `FIXED_DEFECTS.md` (created with the first fixed defect).
- Features, evolutions and user requests: [BACKLOG.md](BACKLOG.md) (`OPCUA-F-<n>`).
- Issues: https://github.com/openflexo-team/openflexo-opc-ua/issues

## License

Dual-licensed under the EUPL (1.1 or later) and the GNU GPL (3 or later), as stated in the header of each source file;
[LICENSE](LICENSE) holds the text of the GPL.
