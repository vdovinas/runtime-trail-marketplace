# Third-party notices

Runtime Trail includes software developed by third parties. Their applicable license terms remain in effect independently of the Runtime Trail End-User License Agreement. Copyrights and trademarks remain with their respective owners.

This inventory covers the IntelliJ IDEA Marketplace distribution of Runtime Trail 0.1.0, including libraries embedded in its Java agent and extension. It is based on the contents of the packaged distribution, not the project's build/test dependency list.

## Components directly distributed with the plugin

| Component | Version | License and accompanying notices |
| --- | --- | --- |
| [OpenTelemetry Java Agent](https://github.com/open-telemetry/opentelemetry-java-instrumentation/tree/v2.34.0) | 2.34.0 | [Apache License 2.0](licenses/opentelemetry-javaagent-2.34.0/LICENSE); [upstream dependency license report](licenses/opentelemetry-javaagent-2.34.0/licenses.md) |
| [Jackson Databind](https://github.com/FasterXML/jackson-databind) | 2.21.2 | [Apache License 2.0](licenses/jackson-databind-2.21.2/LICENSE), [NOTICE](licenses/jackson-databind-2.21.2/NOTICE) |
| [Jackson Core](https://github.com/FasterXML/jackson-core) | 2.21.2 | [Apache License 2.0](licenses/jackson-core-2.21.2/LICENSE), [NOTICE](licenses/jackson-core-2.21.2/NOTICE) |
| [Jackson Annotations](https://github.com/FasterXML/jackson-annotations) | 2.21 | [Apache License 2.0](licenses/jackson-annotations-2.21/LICENSE), [NOTICE](licenses/jackson-annotations-2.21/NOTICE) |

Runtime Trail includes an unmodified upstream OpenTelemetry agent JAR and a separate Runtime Trail extension. The Jackson libraries listed above are included both as separate JARs used by the IDE plugin and as relocated classes inside the extension. Relocation changes package names; it does not change third-party license rights. The notices of the individual Jackson artifacts are retained here rather than relying on a single merged notice from the shaded extension.

## Libraries bundled inside OpenTelemetry Java Agent 2.34.0

The upstream agent's `META-INF/licenses/licenses.md` enumerates 64 distinct dependency coordinates (69 license entries, including entries repeated under multiple license categories). The original report is reproduced without changes:

- [Complete versioned dependency inventory and embedded notices](licenses/opentelemetry-javaagent-2.34.0/licenses.md).
- [Original Apache License 2.0 for the Java agent](licenses/opentelemetry-javaagent-2.34.0/LICENSE).
- [ASM 9.11.1 BSD license and copyright](licenses/opentelemetry-javaagent-2.34.0/ASM-LICENSE.txt), from the project's license URL in the exact version's binary manifest; the source artifact carries the same attribution.
- [Protocol Buffers Java 4.35.0 BSD license and copyright](licenses/opentelemetry-javaagent-2.34.0/PROTOBUF-LICENSE.txt), from the upstream v35.0 source release.
- The upstream report links to its bundled Byte Buddy, Jackson 2.23.x, SLF4J (MIT), and Zipkin license and notice files. Those files are preserved at the same relative paths, including original copyright notices.

Components listed under Apache License 2.0 are covered by the Apache license text above and the applicable individual notices. The BSD and MIT texts and copyright notices are retained for the components to which those licenses apply.

The upstream report's project and license links are supplied by the respective upstream project. The installed plugin distribution includes a copy of this notice and the accompanying `licenses/` directory, in addition to the license materials inside the original third-party JARs.

Runtime Trail's proprietary code is governed separately by its EULA published in the [project documentation repository](https://github.com/vdovinas/runtime-trail-marketplace). Nothing in that EULA limits rights granted under third-party licenses.

For questions about third-party attribution, contact [runtimetrail.support@gmail.com](mailto:runtimetrail.support@gmail.com).

