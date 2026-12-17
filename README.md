# UPPAAL Meta-Model [![Java CI with Maven](https://github.com/uppaal-emf/uppaal-metamodel/actions/workflows/build.yml/badge.svg)](https://github.com/uppaal-emf/uppaal-metamodel/actions/workflows/build.yml)
An Eclipse EMF based Meta-Model for networks of timed automata as they appear in UPPAAL (https://uppaal.org/).
Intended to be used as a library for other model based tooling.
Depends on the Eclipse Modeling Framework and -Libraries. Built using Eclipse Tycho.

## HowTo Build
Building with Maven requires a Java Development Kit 21 or newer. No `toolchains.xml` is needed:
the bundles are still compiled for Java 11 (`--release 11`) and therefore run on Java 11 and newer.

You can build from the root directory by executing `./mvnw compile` on Linux and
MacOS and by `mvnw.cmd compile` on Windows respectively.

Note that code generation from the `org.uppaal.model/model/uppaal.genmodel` Generator Model
is part of the build process and therefore generated sources are *not* checked in.
Code Generation is conducted during the built via a Modelling Workflow described in
`org.uppaal.model/src/org/uppaal/GenerateModel.mwe2`. 

## Packaging
To retrieve installable packages execute the `package` maven goal.
Binary and source bundles are aggregated under `org.uppaal.model.package/target`
(See the descriptors under `org.uppaal.model.package/src/assembly/`).

The `package` goal also tries to resolve all `p2` dependencies to real maven ones
and strip all build-related configuration from the `pom.xml` files.
The following plugin configurations take care of this:
```
<plugin>
	<groupId>org.eclipse.tycho</groupId>
	<artifactId>tycho-packaging-plugin</artifactId>
	<version>${tycho-version}</version>
	<executions>
		<execution>
			<id>prepare-tycho-pom</id>
			<phase>prepare-package</phase>
			<goals>
				<goal>update-consumer-pom</goal>
			</goals>
			<configuration>
				<deleteOnExit>true</deleteOnExit>
				<includeP2Dependencies>true</includeP2Dependencies>
				<mapP2Dependencies>true</mapP2Dependencies>
			</configuration>
		</execution>
	</executions>
</plugin>
<plugin>
	<groupId>org.codehaus.mojo</groupId>
	<artifactId>flatten-maven-plugin</artifactId>
	<version>1.3.0</version>
	<executions>
		<execution>
			<id>flatten-pom</id>
			<phase>prepare-package</phase>
			<goals>
				<goal>flatten</goal>
			</goals>
			<configuration>
				<flattenMode>defaults</flattenMode>
				<flattenDependencyMode>direct</flattenDependencyMode>
			</configuration>
		</execution>
		<execution>
			<id>clean-flattened-pom</id>
			<phase>clean</phase>
			<goals>
				<goal>clean</goal>
			</goals>
		</execution>
	</executions>
</plugin>
```

## Update Site
The p2 repository (Eclipse update site) built from the latest commit on `main` is published on GitHub Pages:
`https://uppaal-emf.github.io/uppaal-metamodel/`

Use it in Eclipse via *Help > Install New Software...*, or as a location in a target definition:
```
<location includeAllPlatforms="false" includeConfigurePhase="true" includeMode="planner" includeSource="true" type="InstallableUnit">
	<repository location="https://uppaal-emf.github.io/uppaal-metamodel/"/>
	<unit id="org.uppaal.model" version="0.0.0"/>
</location>
```
The p2 repository of each release is attached to the corresponding GitHub release as a zip file.
It can be used as a local update site (*Add... > Archive...*).

The repository is built by the `org.uppaal.model.repository` module (see `category.xml`),
which contains the `org.uppaal.model.feature` feature and the corresponding source bundles.

## CI Configuration
There are two CI workflow files under `.github/workflows/`:
* `build.yml` runs the maven `package` goal whenever a commit is pushed to main or a pull request to main.
The build is run under Windows, Ubuntu and MacOS, after which all artifacts from the Ubuntu Build are uploaded.
For pushes to main, the p2 repository is then deployed to GitHub Pages (see [Update Site](#update-site)).
* `release.yml` runs whenever a release is published on github. It then performs a release build under Ubuntu, deploys all artifacts to github packages and attaches the p2 repository to the release (see [Update Site](#update-site)).

### CI Friendly Versions
This project uses mavens CI friendly versioning scheme. This means that the version qualifier defaults to `-SNAPSHOT`, but can be overridden by `-Dqualifier=.<qualifier> -DforceContextQualifier=<qualifier>` maven args to build a release.
In the release CI, `<qualifier>` is replaced with the datetime format `YYmmddHHmm` of the current commit (See https://tycho.eclipseprojects.io/doc/latest/tycho-packaging-plugin/build-qualifier-mojo.html and https://maven.apache.org/maven-ci-friendly.html).
