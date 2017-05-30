Fix Issues


packages.js:2572 Uncaught TypeError: Cannot convert undefined or null to object
    at Function.from (native)
    at _toConsumableArray (http://localhost:3000/dashboard/js/fields.js:8344:182)
    at Object.addItem (http://localhost:3000/dashboard/js/fields.js:8396:21)
    at Object.r (http://localhost:3000/dashboard/js/packages.js:2571:23)
    at i (http://localhost:3000/dashboard/js/packages.js:2162:86)
    at Object.s [as executeDispatchesInOrder] (http://localhost:3000/dashboard/js/packages.js:2164:9)
    at d (http://localhost:3000/dashboard/js/packages.js:2123:243)
    at v (http://localhost:3000/dashboard/js/packages.js:2123:369)
    at Array.forEach (native)
    at r (http://localhost:3000/dashboard/js/packages.js:2935:38)
    at Object.processEventQueue (http://localhost:3000/dashboard/js/packages.js:2139:17)

With 
organizations: {
		type: Types.List, fields: {
			isOwner: {type: Types.Boolean, default: false},
			organizationId: {type: Types.Relationship, ref: 'Organization'},
			isActive: {type: Types.Boolean, default: true},
			isManager: {type: Types.Boolean, default: false},
			teams: {
				type: Types.List, fields: {
					teamId: {type: Types.Relationship, ref: 'Team'},
					isLeader: {type: Types.Boolean, default: false}
				}
			}
		}
	},