When editing AgentCore JSON config files, reference the corresponding .ts file here for type definitions, exact enum values, defaults, and validation constraints (marked with @regex, @min, and @max). Run agentcore validate after making changes.

File	        JSON Config	            Purpose
agentcore.ts	agentcore.json	    Project resources, including gateways
aws-targets.ts	aws-targets.json	Deployment targets (account + region)