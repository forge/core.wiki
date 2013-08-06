https://issues.jboss.org/browse/FORGE-957

Desired Features:

1. Given a Runtime, permit the installation of proper BOMs
2. Permit a Runtime change. Example: A project uses Community BOM. It should permit an update to the correspondent WFK or EAP BOMs
3. Update existing BOMs (check with the stacks has a newer release)
4. Analyze dependencies that uses versions (or managed versions) and propose a change to use a BOM that satisfies that dependency
  * In case of javax.xxx dependencies, propose change to org.jboss.spec.javax.xxx dependencies  

Implementation details:

* Stacks-client can provide the download and parse of the stacks.yaml file

Considerations:

I recently proposed a stacks.yaml file format update. If it is approved, this addon should be built considering this new format.