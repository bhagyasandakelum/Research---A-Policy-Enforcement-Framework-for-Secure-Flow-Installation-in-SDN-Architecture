# Abstract

Software-Defined Networking (SDN) separates network control from packet forwarding,
allowing controller applications to install flow rules dynamically. However, rules from
different applications or rules that are misconfigured may overlap and cause behavior that
violates network security policies. This study proposes a lightweight, rule-based guard
that checks selected flow requests against authorization policies and previously accepted
rules before installation. The solution will be implemented in the Ryu SDN controller
and evaluated using Mininet with Open vSwitch. Experiments will use a documented set
of labeled cases: permitted flows, prohibited flows, non-conflicting rules, and overlapping
rules with contradictory actions. The guard will be compared with a baseline controller
using violation-prevention rate, conflict detection rate, false-rejection rate, rule-decision
latency and basic network functionality. Expected outcomes are a working prototype, a
reproducible test suite and evidence about the security benefit and processing overhead
of pre-installation checks in the selected scenarios.
