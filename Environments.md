DHS has split their service into two environments for testing purposes. The environments are named **Staging** and **Production**. Each of these environments have separate URLs, API keys, managements dashboards, and ORI formats.

## Staging

**Service URL**: https://extsvcs-atst.dhs.state.mn.us

**Dashboard**: https://maarc.staging.dhs.state.mn.us/Account/Login

**ORI Format**: TEST{ncic_ori_here}

The staging environment is where most of the development API calls will be going to. MNIT can manually populate a MAARC report to be retrieved but they need to be contacted each time you need a new report.

**Recommendation**: for a faster feedback loop during development, create a local endpoint which mimics the response format of a [fully populated MAARC report](#). 

## Production

**Service URL**: https://extsvcs.dhs.state.mn.us

**Dashboard**: https://maarc.dhs.state.mn.us/Account/Login

**ORI Format**: {ncic_ori_here}

Production is where live data will come through to your application. Once testing and validation is completed with DHS, you will need to ensure your application's API calls are pointed at the production URL.