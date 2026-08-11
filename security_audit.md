const { PrismaClient } = require('@prisma/client');
const prisma = new PrismaClient();

/**
 * Controller to handle searching hospitals and incubators safely using Prisma Client.
 * Replaces unsafe raw SQL queries with parameterized ORM queries to prevent SQL Injection (CWE-89).
 */
const search = async (req, res, next) => {
  try {
    const {
      governorate,
      city,
      name,
      hospitalName,
      type,
      incubatorType,
      minPrice,
      maxPrice,
      available,
      isAvailable,
      status,
    } = req.query;

    const where = {};

    // Filter by Governorate safely
    if (governorate && typeof governorate === 'string' && governorate.trim() !== '') {
      where.governorate = {
        contains: governorate.trim(),
        mode: 'insensitive',
      };
    }

    // Filter by City safely
    if (city && typeof city === 'string' && city.trim() !== '') {
      where.city = {
        contains: city.trim(),
        mode: 'insensitive',
      };
    }

    // Filter by Hospital Name safely
    const targetName = name || hospitalName;
    if (targetName && typeof targetName === 'string' && targetName.trim() !== '') {
      where.name = {
        contains: targetName.trim(),
        mode: 'insensitive',
      };
    }

    // Filter by Incubator relations safely
    const incubatorFilter = {};

    const targetType = type || incubatorType;
    if (targetType && typeof targetType === 'string' && targetType.trim() !== '') {
      incubatorFilter.type = {
        contains: targetType.trim(),
        mode: 'insensitive',
      };
    }

    const avail = available !== undefined ? available : isAvailable;
    if (avail !== undefined && avail !== '') {
      if (avail === 'true' || avail === true || avail === '1') {
        incubatorFilter.isAvailable = true;
      } else if (avail === 'false' || avail === false || avail === '0') {
        incubatorFilter.isAvailable = false;
      }
    }

    if (status && typeof status === 'string' && status.trim() !== '') {
      incubatorFilter.status = {
        equals: status.trim(),
        mode: 'insensitive',
      };
    }

    const parsedMinPrice = parseFloat(minPrice);
    const parsedMaxPrice = parseFloat(maxPrice);

    if (!isNaN(parsedMinPrice) || !isNaN(parsedMaxPrice)) {
      incubatorFilter.price = {};
      if (!isNaN(parsedMinPrice)) {
        incubatorFilter.price.gte = parsedMinPrice;
      }
      if (!isNaN(parsedMaxPrice)) {
        incubatorFilter.price.lte = parsedMaxPrice;
      }
    }

    if (Object.keys(incubatorFilter).length > 0) {
      where.incubators = {
        some: incubatorFilter,
      };
    }

    const results = await prisma.hospital.findMany({
      where,
      include: {
        incubators: Object.keys(incubatorFilter).length > 0 ? { where: incubatorFilter } : true,
      },
    });

    return res.status(200).json(results);
  } catch (error) {
    return next(error);
  }
};

module.exports = {
  search,
};